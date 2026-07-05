# Prompt Engineering

## Overview

Sistem ini memiliki **5 prompt file** yang masing-masing punya peran spesifik. Semua prompt dipisah ke modul tersendiri di `agents/prompt/` — tidak ada prompt yang di-hardcode di dalam logic file. Ini keputusan desain yang disengaja untuk maintainability dan separation of concerns.

```
agents/prompt/
├── orchestrator_prompt.py   # Routing rules + tool selection logic
├── rag_prompt.py            # Query clarification + output format untuk RAG
├── sql_prompt.py            # SQL generation rules + DB schema
├── hybrid_prompt.py         # SQL filter extraction + RAG clarification untuk hybrid
```

---

## Kenapa Prompt Dipisah ke File Terpisah?

Pendekatan umum yang sering dilihat di project LLM adalah prompt di-hardcode langsung di dalam fungsi:

```python
# Pendekatan yang TIDAK dipakai di project ini
def search_products(query):
    response = openai.chat.completions.create(
        messages=[{"role": "system", "content": "You are a product search assistant..."}]
    )
```

Project ini memisahkan prompt ke file sendiri karena beberapa alasan:

**1. Single responsibility** — file logic (`tools.py`, `orchestrator.py`) hanya berisi flow control dan API calls. Isi instruksi LLM ada di tempat yang berbeda dan bisa diubah tanpa menyentuh logic.

**2. Prompt iteration tanpa risiko** — kalau ingin refine phrasing prompt, tidak perlu takut accidentally break logic di sekitarnya. Edit file prompt → test → done.

**3. Easier collaboration** — anggota tim yang fokus ke prompt engineering tidak perlu paham seluruh codebase untuk bisa improve prompt.

**4. Testability** — prompt bisa di-import dan di-test secara isolated.

---

## Prompt 1 — `ORCHESTRATOR_PROMPT`

**File:** `agents/prompt/orchestrator_prompt.py`  
**Dipakai di:** `agents/orchestrator.py` — dipass sebagai `SystemMessage` di awal setiap ReAct loop

### Peran

Ini adalah prompt paling kritis di sistem — menentukan tool mana yang dipanggil untuk setiap query. LLM membaca prompt ini dan memutuskan apakah perlu memanggil `search_products`, `query_database`, `hybrid_search`, atau kombinasinya.

### Struktur Prompt

```
1. Role definition
   → "Kamu adalah asisten AI untuk platform e-commerce Olist Brazil"

2. Tool descriptions (per tool)
   → Kapan dipanggil, contoh pertanyaan yang cocok, contoh yang TIDAK cocok

3. Aturan penting (RULES)
   → Behavior global yang harus selalu diikuti
```

### Teknik: Positive + Negative Examples

Setiap tool description tidak hanya menyebutkan kapan tool dipanggil, tapi juga secara eksplisit menyebutkan kapan tool **tidak** boleh dipanggil:

```
2. query_database — gunakan untuk pertanyaan tentang:
   - Angka, jumlah, total, rata-rata, ranking
   ...
   JANGAN gunakan query_database untuk:
   - "review terbaik", "rating tertinggi" → review_score ada di Qdrant, gunakan search_products
   - Review score, rating, atau ulasan produk → data ini ada di Qdrant
```

**Kenapa perlu negative examples?**

Tanpa negative examples, LLM cenderung memilih tool berdasarkan keyword superficial. Kata "tertinggi" bisa membuat LLM memilih `query_database` (karena terdengar seperti aggregation), padahal kalau konteksnya "review tertinggi", data-nya ada di Qdrant dan harus pakai `search_products`. Negative examples secara eksplisit menutup ambiguitas ini.

### Teknik: Contoh Konkret dengan Arrow Notation

```
- Produk apa yang reviewnya paling bagus? → search_products
- Produk dengan rating tertinggi → search_products
- Rekomendasi produk berdasarkan ulasan pelanggan → search_products
- Pertanyaan yang menyebut "seller" + "review" → gunakan hybrid_search
```

Format `pertanyaan → tool` lebih efektif daripada deskripsi abstrak karena LLM bisa pattern-match langsung ke contoh yang paling mirip dengan query user.

### Aturan Global di Bagian RULES

```
- JANGAN jawab dari pengetahuan umum — SELALU panggil minimal satu tool
- Jika pertanyaan butuh rekomendasi DAN statistik, panggil KEDUA tool
- Selalu jawab dalam bahasa yang sama dengan user (Indonesia atau English)
- Mata uang dalam Brazilian Real (R$)
- Jika tool tidak menemukan data, sampaikan dengan jujur — jangan karang data
- review_score dan data ulasan pelanggan HANYA ada di Qdrant — SELALU gunakan
  search_products untuk semua pertanyaan tentang review
```

Aturan `JANGAN jawab dari pengetahuan umum` sangat penting untuk RAG system — tanpa aturan ini, LLM bisa saja menjawab dari training data-nya sendiri alih-alih dari data Olist yang actual. Ini yang disebut sebagai "grounding" — memaksa LLM untuk selalu berbasis pada data yang diberikan.

---

## Prompt 2 — `RAG_PROMPT`

**File:** `agents/prompt/rag_prompt.py`  
**Dipakai di:** `tools.py` → `search_products()` — step query clarification sebelum embedding

### Peran

Menerima query user yang conversational dan mereformulasi menjadi search query yang lebih efektif untuk embedding ke Qdrant.

### Teknik: Field Enumeration

Prompt secara eksplisit menyebutkan field apa saja yang tersedia di database:

```
FIELD YANG TERSEDIA DARI DATABASE
- category_en: kategori produk dalam English
- avg_score: rata-rata skor ulasan pelanggan (skala 1-5)
- total_reviews: jumlah total ulasan
- price_avg, price_min, price_max: range harga dalam R$
- seller_cities: kota-kota seller yang menjual produk ini
```

**Kenapa perlu enumerate fields?**

LLM perlu tahu field apa yang tersedia agar bisa memberikan output yang sesuai dengan struktur data aktual. Tanpa ini, LLM bisa saja mencoba menampilkan field yang tidak ada (hallucination) atau mengabaikan field penting yang tersedia.

### Teknik: Format Output yang Ditetapkan

```
FORMAT OUTPUT
Gunakan format ini untuk setiap produk:

**Produk [nomor]**
- Kategori: [category_en]
- Rating: [avg_score]/5 ([total_reviews] ulasan)
- Harga: R$ [price_min] - R$ [price_max]
- Seller di: [seller_cities]
```

Format yang ditetapkan secara eksplisit memastikan output konsisten terlepas dari variasi query. Ini penting karena output tool ini akan dibaca kembali oleh LLM di ReAct loop untuk dijadikan final answer.

### Teknik: Conditional Sorting Instructions

```
- Jika user tanya "review terbaik" atau "rating tertinggi" → urutkan dari avg_score tertinggi
- Jika user tanya harga murah → urutkan dari price_min terendah
```

LLM diberi instruksi untuk menginterpretasikan intent user dan menyesuaikan presentasi hasil — bukan sekadar dump raw data.

---

## Prompt 3 — `SQL_PROMPT` + `DB_SCHEMA`

**File:** `agents/prompt/sql_prompt.py`  
**Dipakai di:** `tools.py` → `query_database()` dan sebagai import di `hybrid_prompt.py`

### Peran

Menghasilkan valid SQLite query dari pertanyaan natural language user. Ini adalah Text-to-SQL prompt.

### Teknik: Schema Injection

Seluruh database schema di-pass sebagai string ke dalam prompt:

```python
sql_prompt = SQL_PROMPT.format(
    question=question,
    DB_SCHEMA=DB_SCHEMA
)
```

LLM tidak punya akses langsung ke database — semua yang perlu diketahui tentang struktur data ada di `DB_SCHEMA` string yang diinjeksikan ke prompt. Schema mencakup nama tabel, nama kolom dengan tipe data, dan relationships antar tabel.

**Kenapa relationships perlu disebutkan eksplisit?**

```
RELATIONSHIPS
- orders.order_id = order_items.order_id = payments.order_id
- order_items.product_id = product.product_id
- order_items.seller_id = seller.seller_id
- orders.customer_id = customers.customer_id
```

Tanpa ini, LLM harus menebak bagaimana cara JOIN antar tabel berdasarkan nama kolom saja — dan bisa salah. Menyebutkan relationships secara eksplisit mengeliminasi ambiguitas dan menghasilkan JOIN yang benar.

### Teknik: SQLite-specific Rules

```
RULES
- Untuk date filtering: gunakan strftime('%Y', order_purchase_timestamp) = '2017'
  BUKAN YEAR() — SQLite tidak support fungsi tersebut
- Untuk text comparisons: gunakan LIKE dengan % wildcard dan LOWER()
- Selalu gunakan product_category_name_english bukan product_category_name
- Default LIMIT 10 kecuali pertanyaan minta count/sum/avg spesifik
```

LLM dilatih pada berbagai SQL dialek (MySQL, PostgreSQL, SQL Server) dan bisa saja menghasilkan syntax yang tidak valid di SQLite. Rules ini secara eksplisit melarang fungsi yang tidak tersedia dan mewajibkan alternatifnya.

### Teknik: Output Constraint

```
Return ONLY the raw SQL query — no explanation, no markdown, no backticks.
```

Meskipun ada instruction ini, LLM kadang masih menambahkan markdown code block. Karena itu ada sanitization di kode:

```python
sql_query = sql_query.replace("```sql", "").replace("```", "").strip()
```

Ini contoh defensive programming: prompt sudah mencegah, tapi kode juga siap menangani kalau pencegahan gagal.

---

## Prompt 4 — `HYBRID_SQL_PROMPT`

**File:** `agents/prompt/hybrid_prompt.py`  
**Dipakai di:** `tools.py` → `hybrid_search()` — step pertama untuk extract filter categories

### Peran

Berbeda dari `SQL_PROMPT` yang menghasilkan SQL untuk menjawab pertanyaan, `HYBRID_SQL_PROMPT` menghasilkan SQL yang tugasnya **hanya** mengekstrak kategori produk yang relevan untuk dijadikan filter Qdrant.

### Perbedaan dengan SQL_PROMPT

```
SQL_PROMPT          → generate SQL untuk menjawab pertanyaan user
HYBRID_SQL_PROMPT   → generate SQL untuk dapat daftar kategori (bukan jawaban)
```

Constraints di `HYBRID_SQL_PROMPT` lebih ketat:

```
RULES
- Return ONLY product_category_name_english from product table
- Use DISTINCT to avoid duplicate categories
- Use LIMIT 10
```

LLM tidak perlu menghasilkan SQL yang menjawab pertanyaan lengkap — hanya perlu mendapatkan kategori yang relevan. Constraint ini mencegah LLM over-engineer query-nya.

---

## Prompt 5 — `HYBRID_RAG_PROMPT`

**File:** `agents/prompt/hybrid_prompt.py`  
**Dipakai di:** `tools.py` → `hybrid_search()` — step query clarification untuk embedding

### Peran

Sama seperti `RAG_PROMPT` tapi untuk konteks hybrid search — menerima query user dan mereformulasi untuk embedding, dengan awareness bahwa hasil search sudah akan difilter berdasarkan kategori dari SQL.

---

## `TRANSLATE_PROMPT`

**File:** `agents/prompt/rag_prompt.py`  
**Dipakai di:** `tools.py` → `search_products()` dan `hybrid_search()`

### Peran

Data di Qdrant sebagian besar dalam bahasa Portuguese (bahasa asli dataset Olist Brazil). Setelah hasil diambil dari Qdrant, `TRANSLATE_PROMPT` menginstruksikan LLM untuk menerjemahkan teks review dan nama kategori ke English sebelum dikembalikan ke Orchestrator.

```python
TRANSLATE_PROMPT = """Translate this product review text from Portuguese to English.
Also translate category names to English.
Keep the format intact:
{text}"""
```

Instruksi `Keep the format intact` penting — tanpa ini LLM bisa saja me-reformat output dan merusak struktur yang sudah ditetapkan oleh `RAG_PROMPT`.

---

## Prompt Interaction Map

Berikut bagaimana semua prompt berinteraksi dalam satu request:

```
Query: "produk elektronik dari seller São Paulo yang reviewnya bagus"
           ↓
[ORCHESTRATOR_PROMPT] → LLM decide: hybrid_search
           ↓
[HYBRID_SQL_PROMPT] → LLM generate SQL untuk extract kategori
           ↓ (SQL result: ["electronics", "computers_accessories"])
[HYBRID_RAG_PROMPT] → LLM clarify query untuk embedding
           ↓ (clarified: "electronics products good reviews São Paulo seller")
  embed → Qdrant search with filter
           ↓ (5 hasil dalam Portuguese)
[TRANSLATE_PROMPT] → LLM translate hasil ke English
           ↓
[ORCHESTRATOR_PROMPT] → LLM formulasi final answer dari ToolMessage
           ↓
Final answer ke user
```

Untuk satu query hybrid, ada **4 LLM calls** yang terjadi secara sequential, masing-masing dengan prompt yang berbeda dan tujuan yang spesifik.

---

## Prompt Design Principles Summary

| Prinsip | Implementasi |
|---|---|
| Separation of concerns | Setiap prompt di file terpisah, tidak di-hardcode di logic |
| Positive + negative examples | Orchestrator prompt eksplisit menyebut kapan tool TIDAK dipanggil |
| Concrete examples | Format `pertanyaan → tool` untuk routing yang akurat |
| Schema injection | DB schema di-pass ke prompt, bukan diakses langsung |
| Output constraints | Format output ditetapkan eksplisit di setiap prompt |
| SQLite-specific rules | Fungsi yang tidak tersedia di SQLite dilarang eksplisit |
| Grounding rules | LLM dilarang jawab dari general knowledge — wajib panggil tool |
| Defensive coding | Sanitization di kode sebagai backstop kalau prompt constraint gagal |
