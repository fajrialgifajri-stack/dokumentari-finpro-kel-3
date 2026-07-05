# System Architecture

## Overview

Olist E-commerce AI Assistant dibangun dengan arsitektur **3-layer** yang memisahkan concerns secara tegas: transport & security di layer API, decision-making di layer Orchestrator, dan data retrieval di layer Tools. Setiap layer punya tanggung jawab tunggal dan tidak saling tahu detail implementasi layer lainnya.

```
┌─────────────────────────────────────────────────────────────┐
│                     USER (Streamlit UI)                      │
└─────────────────────────┬───────────────────────────────────┘
                          │ HTTP POST /chat
┌─────────────────────────▼───────────────────────────────────┐
│                    LAYER 1 — FastAPI                         │
│                                                              │
│  • Input validation (Pydantic — max 500 char, UUID check)   │
│  • Rate limiting (20 req/min per session, thread-safe)       │
│  • CORS (hanya izinkan localhost:8501)                       │
│  • Global error handler (no stack trace leak)                │
└─────────────────────────┬───────────────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────────────┐
│                 LAYER 2 — Orchestrator                       │
│                    (orchestrator.py)                         │
│                                                              │
│  ┌─ Security Gate 1 ──────────────────────────────────────┐ │
│  │  Prompt Injection Detection (regex-based)               │ │
│  │  → blocked: return generic rejection message            │ │
│  └────────────────────────────────────┬───────────────────┘ │
│                                       │ lolos               │
│  ┌─ Security Gate 2 ──────────────────▼───────────────────┐ │
│  │  Relevance Guard (LLM-based)                            │ │
│  │  → irrelevant: return generic rejection message         │ │
│  └────────────────────────────────────┬───────────────────┘ │
│                                       │ lolos               │
│  ┌─ ReAct Loop (max 5 iterasi) ───────▼───────────────────┐ │
│  │  LLM decide tool → execute → append result → repeat    │ │
│  │  Sliding window memory: 10 pesan terakhir per session   │ │
│  │  @observe (Langfuse tracing)                            │ │
│  └────────────────────────────────────┬───────────────────┘ │
└─────────────────────────┬───────────────────────────────────┘
                          │ tool call
┌─────────────────────────▼───────────────────────────────────┐
│                   LAYER 3 — Tools                            │
│                     (tools.py)                               │
│                                                              │
│  ┌───────────────┐  ┌───────────────┐  ┌─────────────────┐  │
│  │search_products│  │query_database │  │  hybrid_search  │  │
│  │               │  │               │  │                 │  │
│  │  RAG Agent    │  │   SQL Agent   │  │  SQL + RAG      │  │
│  │               │  │               │  │                 │  │
│  │  Qdrant       │  │  GPT generate │  │  SQL → extract  │  │
│  │  semantic     │  │  SQL →        │  │  categories →   │  │
│  │  search via   │  │  execute      │  │  Qdrant filter  │  │
│  │  embeddings   │  │  SQLite       │  │  search         │  │
│  └───────┬───────┘  └───────┬───────┘  └────────┬────────┘  │
│          │                  │                    │           │
│       Qdrant             SQLite               Qdrant +      │
│       Cloud              (olist.db)           SQLite        │
└─────────────────────────────────────────────────────────────┘
```

---

## Layer 1 — FastAPI (`api/main.py`)

FastAPI berperan sebagai **pintu masuk tunggal** ke sistem. Semua request harus melewati validasi di layer ini sebelum menyentuh logic agent apapun.

### Responsibilities

**Input Validation via Pydantic**

Dua field divalidasi di `ChatRequest`:
- `message` — tidak boleh kosong, maksimal 500 karakter. Batas 500 karakter dipilih karena cukup untuk pertanyaan natural language yang kompleks, tapi mencegah abuse berupa prompt yang sangat panjang yang bisa dipakai untuk context stuffing.
- `session_id` — harus format UUID v4 yang valid. Enforcement ini penting: kalau frontend bisa kirim arbitrary string sebagai session ID, session store bisa di-pollute atau di-enumerate.

**Rate Limiting**

Implementasi menggunakan in-memory dictionary dengan `threading.Lock()`:

```
Max 20 request per 60 detik per session_id
```

Sliding window approach: setiap timestamp request disimpan, dan setiap kali ada request baru, timestamp yang sudah expired (> 60 detik lalu) dibuang dulu sebelum counter dihitung. Ini lebih fair dibanding fixed window karena tidak ada "reset mendadak" di awal menit baru.

`threading.Lock()` dipakai untuk mencegah race condition — kalau dua request datang bersamaan dan sama-sama baca counter sebelum salah satunya sempat write, keduanya bisa sama-sama lolos padahal seharusnya salah satu ditolak.

**CORS Policy**

Hanya mengizinkan origin `http://localhost:8501` dan `http://127.0.0.1:8501` (Streamlit). Browser akan menolak request dari origin lain secara otomatis di level network.

**Global Error Handler**

Semua unhandled exception di-catch di level middleware dan dikembalikan sebagai response generik tanpa detail error. Stack trace hanya muncul di server log, tidak pernah di response body.

### Why FastAPI?

FastAPI dipilih karena beberapa alasan:
- **Pydantic integration native** — validasi input otomatis dengan error message yang jelas (422 Unprocessable Entity)
- **Async-ready** — meskipun implementasi saat ini sync, FastAPI memudahkan migrasi ke async kalau throughput perlu ditingkatkan
- **Auto-generated docs** — OpenAPI docs tersedia otomatis di `/docs`, memudahkan testing dan debugging selama development

---

## Layer 2 — Orchestrator (`agents/orchestrator.py`)

Orchestrator adalah **otak sistem** — tempat semua decision-making terjadi. Ada dua fungsi utama di layer ini: security filtering dan agent loop.

### Security Gate 1 — Prompt Injection Detection (Regex-based)

Sebelum query menyentuh LLM manapun, regex pattern matching dijalankan untuk mendeteksi pola prompt injection yang umum:

| Kategori | Contoh Pattern |
|---|---|
| Instruction override | `ignore previous instructions`, `forget everything` |
| Role hijacking | `you are now a [X]`, `act as if you are` |
| Data exfiltration | `reveal your system prompt`, `show api key` |
| SQL injection | `DROP TABLE`, `DELETE FROM`, `ALTER TABLE` |
| HTML/script injection | `<script>`, `<iframe>` |
| Jailbreak phrases | `jailbreak`, `DAN mode`, `pretend you have no restrictions` |

**Kenapa regex, bukan LLM?**

Tradeoff yang disengaja. LLM-based detection lebih akurat tapi lebih lambat (tambah 1 API call) dan bisa di-bypass dengan phrasing yang cukup kreatif. Regex lebih cepat, deterministik, dan untuk pattern injection yang well-known, sudah cukup efektif. Regex juga tidak punya false negative pada pattern yang sudah diketahui — kalau pattern-nya ada di list, pasti ter-detect.

Kalau injection terdeteksi, fungsi langsung return pesan generik tanpa menyebut detail pattern apa yang ter-trigger. Ini intentional — tidak mau memberikan informasi ke attacker tentang apa yang berhasil di-detect.

### Security Gate 2 — Relevance Guard (LLM-based)

Query yang lolos regex dikirim ke LLM dengan prompt khusus yang tugasnya hanya satu: jawab `RELEVANT` atau `IRRELEVANT`. LLM diminta mengevaluasi apakah query berkaitan dengan:
- Data Olist e-commerce (produk, seller, order, review, payment)
- Sapaan atau pertanyaan tentang asisten itu sendiri

**Kenapa LLM untuk relevance check, bukan regex?**

Karena bahasa natural terlalu varied untuk di-capture dengan regex. "Tolong buatkan kode Python" dan "apa itu machine learning?" dan "siapa presiden Amerika?" semuanya irrelevant, tapi tidak punya pattern string yang sama. LLM bisa menangkap semantic intent, bukan hanya surface pattern.

**Kenapa tidak langsung masuk ReAct loop dan biarkan LLM reject sendiri?**

Karena kalau dibiarkan masuk loop, LLM tetap akan dipanggil (minimal sekali untuk decide tidak perlu tool), tools mungkin tetap dipanggil, dan baru setelah semua itu LLM return jawaban "maaf tidak relevan". Relevance guard memotong siklus ini sebelum dimulai — lebih hemat token dan lebih predictable behavior-nya.

### ReAct Loop

ReAct (Reasoning + Acting) adalah pattern di mana LLM bergantian antara *reasoning* (memutuskan apa yang perlu dilakukan) dan *acting* (memanggil tool). Implementasinya manual — tidak pakai LangGraph atau agent executor bawaan LangChain.

**Flow satu iterasi:**

```
1. LLM dipanggil dengan messages history + system prompt
2. LLM return response:
   a. Kalau ada tool_calls → execute tools, append ToolMessage ke history, ulangi
   b. Kalau tidak ada tool_calls → ini final answer, return ke user
```

**Kenapa manual, bukan pakai LangGraph?**

LangGraph memberikan lebih banyak kontrol untuk graph-based routing, tapi untuk use case linear seperti ini (satu pertanyaan → tool calls → satu jawaban), manual loop lebih transparan dan mudah di-debug. Setiap step bisa di-log secara eksplisit (`print` statements di kode), dan tidak ada hidden state yang perlu di-trace melalui graph abstraction.

**Batas 5 iterasi** dipasang sebagai safeguard against infinite loop — kalau LLM terus memanggil tools tanpa mencapai final answer dalam 5 iterasi, sistem return pesan timeout. Dalam praktik, pertanyaan normal selesai dalam 1-2 iterasi.

### Session Memory

Memory diimplementasikan sebagai sliding window: hanya 10 pesan terakhir yang disimpan per session.

```python
WINDOW_K = 10  # 5 turn (1 turn = 1 human + 1 AI message)
```

**Trade-off sliding window vs full history:**
- Full history: konteks lebih lengkap, tapi token cost naik linear dengan panjang conversation, dan LLM bisa "terdistraksi" oleh konteks lama yang tidak relevan
- Sliding window: konteks terbatas 5 turn terakhir, tapi token cost terkontrol dan cukup untuk conversation yang natural

Untuk use case eksplorasi data seperti ini, 5 turn sudah cukup — user jarang perlu referensi ke lebih dari 5 pertanyaan sebelumnya dalam satu sesi.

### Observability — Langfuse

`@observe(name="olist-chat")` decorator di fungsi `run()` mengirim trace ke Langfuse untuk setiap request. Yang ter-trace: input query, output final answer, dan durasi eksekusi. Ini memungkinkan monitoring latency dan melihat pola pertanyaan user secara agregat tanpa perlu logging manual.

---

## Layer 3 — Tools (`agents/tools.py`)

Tools adalah **executor** — mereka tidak punya decision-making, hanya execute apa yang diminta Orchestrator. Setiap tool adalah `@tool` decorated function dari LangChain, yang membuat mereka bisa di-bind ke LLM sebagai callable functions.

Detail cara kerja masing-masing tool dibahas di halaman [Agent & Tools](./Agent-and-Tools).

---

## Data Flow — End to End

Berikut contoh flow untuk query: *"produk elektronik dari seller São Paulo yang reviewnya bagus"*

```
1. POST /chat  {"message": "produk elektronik dari seller São Paulo yang reviewnya bagus"}
       ↓
2. FastAPI validasi: panjang OK, session UUID OK
       ↓
3. Orchestrator — Gate 1: tidak ada injection pattern
       ↓
4. Orchestrator — Gate 2: LLM → "RELEVANT"
       ↓
5. ReAct iterasi 1:
   LLM + ORCHESTRATOR_PROMPT → decide: "ini butuh kombinasi filter + review → hybrid_search"
   tool_calls: [hybrid_search("produk elektronik dari seller São Paulo yang reviewnya bagus")]
       ↓
6. hybrid_search execute:
   a. LLM generate SQL → "SELECT DISTINCT product_category_name_english FROM product
      JOIN order_items ... JOIN seller WHERE LOWER(seller_city) LIKE '%são paulo%'
      AND LOWER(product_category_name_english) LIKE '%electronic%' LIMIT 10"
   b. Execute ke SQLite → dapat list kategori: ["electronics", "computers_accessories", ...]
   c. LLM clarify query untuk embedding
   d. Embed clarified query → vector
   e. Qdrant search dengan filter: metadata.Product_category IN [kategori dari SQL]
   f. Return 5 hasil terfilter
       ↓
7. ReAct iterasi 2:
   LLM terima ToolMessage hasil hybrid_search
   Tidak ada tool_calls lagi → formulasi final answer dalam Bahasa Indonesia
       ↓
8. Response: {"answer": "Berikut rekomendasi produk...", "session_id": "..."}
```

---

## Design Decisions Summary

| Keputusan | Pilihan | Alternatif yang Dipertimbangkan | Alasan |
|---|---|---|---|
| Agent framework | Manual ReAct loop | LangGraph, CrewAI | Lebih transparan, mudah debug, tidak perlu graph abstraction untuk linear flow |
| Injection detection | Regex (gate 1) + LLM (gate 2) | LLM saja | Regex lebih cepat & deterministik untuk known patterns; LLM untuk semantic understanding |
| Memory | Sliding window (10 msg) | Full history, external memory store | Token cost terkontrol, cukup untuk conversational context |
| Review data storage | Qdrant (bukan SQLite) | SQLite saja | Review adalah unstructured text — lebih cocok untuk semantic search daripada SQL filter |
| Rate limiting | In-memory + threading.Lock | Redis, external rate limiter | Cukup untuk single-instance deployment; Redis lebih scalable tapi overkill untuk scope ini |
| SQL generation | LLM generate per request | ORM, query builder | Natural language ke SQL lebih fleksibel; LLM bisa handle variasi phrasing pertanyaan |
