# Technical Documentation — `agents/orchestrator.py`

## Overview

`orchestrator.py` adalah inti dari sistem — tempat semua decision-making terjadi. File ini bertanggung jawab atas tiga hal: security filtering, conversation memory management, dan ReAct loop yang mengkoordinasikan tool calls.

**Dependencies utama:**
- `langchain_openai.ChatOpenAI` — LLM client dengan tool binding
- `langchain_core.messages` — message types untuk conversation history
- `langfuse` — observability via `@observe` decorator
- `agents.tools` — tiga tools yang di-bind ke LLM
- `agents.prompt.orchestrator_prompt` — system prompt untuk ReAct loop

---

## Module-level Setup

```python
llm = ChatOpenAI(
    model="gpt-4o-mini",
    temperature=0.3,
    api_key=os.getenv("OPENAI_API_KEY"),
)

tools          = [search_products, query_database, hybrid_search]
llm_with_tools = llm.bind_tools(tools, tool_choice="auto")

tool_map = {
    "search_products": search_products,
    "query_database":  query_database,
    "hybrid_search":   hybrid_search,
}
```

`llm.bind_tools()` membuat LLM aware terhadap ketiga tools — LangChain secara otomatis mengkonversi `@tool` decorated functions menjadi function schemas yang dimengerti OpenAI API. `tool_choice="auto"` artinya LLM bebas memilih tool mana yang dipanggil, bisa lebih dari satu, atau tidak sama sekali.

`tool_map` adalah dictionary untuk lookup function berdasarkan nama string — dipakai di dalam ReAct loop saat LLM return `tool_calls` yang berisi nama tool sebagai string.

```python
_INJECTION_PATTERNS = [...]
_INJECTION_REGEX = re.compile(
    "|".join(_INJECTION_PATTERNS),
    flags=re.IGNORECASE,
)
```

Regex dikompilasi sekali di module level, bukan di dalam function. Kompilasi regex adalah operasi yang relatif mahal — kalau dilakukan di dalam `detect_injection()`, regex dikompilasi ulang setiap kali function dipanggil. Kompilasi di module level memastikan ini hanya terjadi sekali saat import.

```python
_sessions: dict[str, list] = {}
WINDOW_K = 10
```

In-memory session store. Dictionary sederhana dengan `session_id` sebagai key dan list of messages sebagai value. `WINDOW_K = 10` adalah kapasitas sliding window — 10 pesan = 5 turn (5 human + 5 AI).

---

## `detect_injection(query: str) -> bool`

**Purpose:** mendeteksi apakah query mengandung pola prompt injection yang dikenal menggunakan regex pattern matching.

**Parameters:**
- `query: str` — input mentah dari user sebelum diproses apapun

**Returns:** `True` kalau injection terdeteksi, `False` kalau aman

**Edge cases:**
- Query dalam bahasa selain English → `re.IGNORECASE` flag tidak membantu untuk non-Latin script, tapi pattern injection yang umum hampir selalu dalam English
- Novel injection pattern yang tidak ada di list → tidak terdeteksi (false negative) — ini limitasi yang diketahui, dimitigasi oleh relevance guard di layer berikutnya

```python
def detect_injection(query: str) -> bool:
    return bool(_INJECTION_REGEX.search(query))
```

Satu baris — seluruh complexity ada di `_INJECTION_REGEX` yang sudah dikompilasi di module level. `re.search()` mencari pattern di mana saja dalam string (bukan harus dari awal seperti `re.match()`).

---

## `check_relevance(query: str) -> bool`

**Purpose:** menentukan apakah query relevan dengan konteks Olist e-commerce menggunakan LLM sebagai classifier.

**Parameters:**
- `query: str` — query yang sudah lolos injection detection

**Returns:** `True` kalau relevan, `False` kalau irrelevant

**Edge cases:**
- LLM return teks panjang yang mengandung kedua kata "RELEVANT" dan "IRRELEVANT" → check `"IRRELEVANT" not in response` menangkap ini dengan benar — kalau ada "IRRELEVANT" di response manapun, query ditolak
- LLM timeout atau API error → exception akan di-catch oleh `run()` dan return generic error message
- Sapaan seperti "halo" → diklasifikasikan RELEVANT karena guard prompt secara eksplisit menyebutkan greetings sebagai in-scope

```python
def check_relevance(query: str) -> bool:
    guard_prompt = """..."""

    response = llm.invoke([
        SystemMessage(content=guard_prompt),
        HumanMessage(content=query),
    ])
    return "IRRELEVANT" not in response.content.upper()
```

`llm` (bukan `llm_with_tools`) yang dipakai di sini — relevance check tidak perlu tool binding, hanya butuh text completion sederhana. Memanggil `llm_with_tools` untuk relevance check berisiko LLM mencoba memanggil tool padahal hanya diminta jawab RELEVANT/IRRELEVANT.

---

## Session Management Functions

Tiga function kecil yang mengelola in-memory session store. Dijelaskan sekilas karena straightforward:

**`_get_history(session_id: str) -> list`** — return list messages untuk session tertentu. Kalau session belum ada, `setdefault` otomatis buat entry baru dengan list kosong.

**`_save_turn(session_id: str, human_msg: str, ai_msg: str)`** — append satu turn (human + AI message) ke history, lalu potong kalau sudah melebihi `WINDOW_K`. Pemotongan dilakukan dengan `history[-WINDOW_K:]` — selalu ambil 10 pesan terakhir, buang yang lama.

**`delete_session(session_id: str) -> None`** — hapus session dari dictionary. `dict.pop(session_id, None)` tidak raise error kalau key tidak ada — ini yang membuat `DELETE /session/{id}` selalu return 200 meskipun session tidak ditemukan.

---

## `run(query: str, session_id: str) -> str`

**Purpose:** fungsi utama orchestrator — menjalankan security gates, ReAct loop, dan mengembalikan final answer ke user.

**Parameters:**
- `query: str` — pesan user yang sudah divalidasi oleh FastAPI layer
- `session_id: str` — UUID sesi untuk memory management, default `"default"`

**Returns:** string jawaban untuk dikirim ke user

**Edge cases:**
- Injection terdeteksi → return rejection message, tidak masuk ReAct loop
- Query irrelevant → return rejection message, tidak masuk ReAct loop
- ReAct loop mencapai 5 iterasi tanpa final answer → return timeout message
- Exception apapun di dalam loop → di-catch, log ke server, return generic error message ke user

**Decorator:**
```python
@observe(name="olist-chat")
def run(query: str, session_id: str = "default") -> str:
```

`@observe` dari Langfuse secara otomatis mengirim trace untuk setiap invokasi `run()` — mencatat input, output, dan durasi eksekusi tanpa perlu instrumentasi manual di dalam function body.

### Internal Steps

**Step 1 — Security Gate 1: Injection Detection**
```python
if detect_injection(query):
    print(f"[SECURITY] Prompt injection detected: {query[:100]}")
    return (
        "Maaf, permintaan ini tidak dapat diproses. "
        "Silakan ajukan pertanyaan seputar data Olist E-commerce."
    )
```

Early return — kalau injection terdeteksi, eksekusi berhenti di sini. Tidak ada LLM call, tidak ada tool call, tidak ada token yang terpakai. Log hanya muncul di server (`print`), bukan di response ke user.

**Step 2 — Security Gate 2: Relevance Guard**
```python
if not check_relevance(query):
    print(f"[GUARD] Irrelevant query rejected: {query[:100]}")
    return (
        "Maaf, pertanyaan ini di luar konteks dataset Olist. "
        "..."
    )
```

Sama seperti gate 1 — early return kalau irrelevant. Ini satu-satunya titik di seluruh flow di mana LLM dipanggil tanpa tool binding (untuk relevance classification).

**Step 3 — Build initial messages**
```python
history  = _get_history(session_id)
messages = [SystemMessage(content=ORCHESTRATOR_PROMPT)] + history + [HumanMessage(content=query)]
```

Messages dibangun sebagai list dengan urutan yang penting:
- `SystemMessage` — selalu di posisi pertama, berisi routing rules dan tool descriptions
- `history` — sliding window 10 pesan terakhir dari conversation sebelumnya
- `HumanMessage` — query user saat ini, selalu di posisi terakhir

**Step 4 — ReAct Loop (max 5 iterasi)**

```python
for _ in range(5):
    response = llm_with_tools.invoke(messages)
    messages.append(response)

    if not response.tool_calls:
        ai_reply = response.content
        _save_turn(session_id, query, ai_reply)
        return ai_reply

    for tc in response.tool_calls:
        tool_fn = tool_map.get(tc["name"])
        if tool_fn:
            result = tool_fn.invoke(tc["args"])
            messages.append(ToolMessage(
                content=str(result),
                tool_call_id=tc["id"],
            ))
```

Ini inti dari ReAct pattern. Setiap iterasi:

1. `llm_with_tools.invoke(messages)` → LLM membaca seluruh message history dan memutuskan: apakah perlu memanggil tool, atau sudah cukup untuk menjawab?

2. Response di-append ke `messages` — ini penting. LLM perlu melihat response-nya sendiri di iterasi berikutnya sebagai konteks.

3. **Kalau tidak ada `tool_calls`** → LLM sudah siap menjawab. `response.content` adalah final answer. Save ke history, return ke user. Loop selesai.

4. **Kalau ada `tool_calls`** → untuk setiap tool call:
   - Lookup function di `tool_map` berdasarkan `tc["name"]`
   - Execute dengan `tool_fn.invoke(tc["args"])`
   - Wrap hasil sebagai `ToolMessage` dengan `tool_call_id` yang matching
   - Append ke messages → di iterasi berikutnya LLM bisa baca hasil tool ini

`tool_call_id` harus matching antara `response.tool_calls[i]["id"]` dan `ToolMessage.tool_call_id` — OpenAI API menggunakan ID ini untuk menghubungkan tool call dengan tool result. Kalau tidak matching, API akan error.

**Step 5 — Timeout fallback**
```python
return "Maaf, tidak bisa menyelesaikan permintaan dalam batas iterasi."
```

Kalau loop selesai 5 iterasi tanpa pernah hit `return ai_reply`, ini yang dikembalikan. Dalam praktik, pertanyaan normal selesai dalam 1-2 iterasi.

**Step 6 — Global exception handler**
```python
except Exception as e:
    print(f"[ERROR] run() exception for session {session_id}: {e}")
    return "Maaf, terjadi kesalahan saat memproses permintaan. Silakan coba lagi."
```

Seluruh body `run()` dibungkus dalam try/except. Exception apapun — network error ke OpenAI, Qdrant timeout, unexpected LLM response format — di-catch di sini. Detail error hanya di server log, user hanya melihat pesan generik.

---

## ReAct Loop — Visual Flow

```
messages = [SystemMessage, ...history, HumanMessage]
                    │
                    ▼
         llm_with_tools.invoke(messages)
                    │
         ┌──────────┴──────────┐
         │                     │
   tool_calls?           tidak ada tool_calls
         │                     │
        YES                  return response.content
         │                   (final answer)
         ▼
  untuk setiap tool_call:
    tool_fn = tool_map[tc["name"]]
    result  = tool_fn.invoke(tc["args"])
    messages.append(ToolMessage(result))
         │
         ▼
    iterasi berikutnya
    (max 5 total)
```

---

## Dependency Graph

```
orchestrator.py
  ├── langchain_openai.ChatOpenAI     (LLM client)
  ├── langchain_core.messages
  │     ├── HumanMessage
  │     ├── AIMessage
  │     ├── SystemMessage
  │     └── ToolMessage
  ├── langfuse.observe                (@observe decorator)
  ├── agents.prompt.orchestrator_prompt
  │     └── ORCHESTRATOR_PROMPT      (system prompt)
  └── agents.tools
        ├── search_products          (RAG tool)
        ├── query_database           (SQL tool)
        └── hybrid_search            (Hybrid tool)
```
