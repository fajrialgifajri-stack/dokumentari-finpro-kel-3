# Technical Documentation — `agents/tools.py`

## Overview

`tools.py` berisi tiga `@tool` decorated functions yang menjadi executor di layer paling bawah sistem. Setiap tool adalah specialist — masing-masing punya satu jenis data retrieval yang dikuasai. File ini juga berisi satu helper function dan module-level client initialization.

**Dependencies utama:**
- `openai.OpenAI` — untuk embedding, SQL generation, query clarification, dan translation
- `qdrant_client.QdrantClient` — vector search client
- `sqlite3` — built-in Python, untuk execute SQL ke `olist.db`
- `langchain.tools.tool` — decorator yang mengkonversi function biasa menjadi LangChain tool
- `qdrant_client.models` — `Filter`, `FieldCondition`, `MatchAny` untuk filtered search

---

## Module-level Setup

```python
openai_client = OpenAI(api_key=os.getenv("OPENAI_API_KEY"))
qdrant_client = QdrantClient(
    url=os.getenv("QDRANT_URL"),
    api_key=os.getenv("QDRANT_API_KEY"),
    timeout=60,
)

COLLECTION_NAME = os.getenv("QDRANT_COLLECTION", "olist_data_3")
EMBED_MODEL     = "text-embedding-3-small"
DB_PATH         = os.getenv("DB_PATH", "./data/sql/olist.db")
```

Semua client diinisialisasi di module level — bukan di dalam function. Alasannya sama dengan `_INJECTION_REGEX` di orchestrator: inisialisasi client adalah operasi mahal (membuat koneksi, handshake) yang tidak perlu diulang setiap kali function dipanggil.

`timeout=60` di QdrantClient mengakomodasi latensi Qdrant Cloud — cloud vector search bisa lebih lambat dari local deployment, terutama untuk collection besar.

`os.getenv("QDRANT_COLLECTION", "olist_data_3")` — nilai default `"olist_data_3"` sebagai fallback kalau environment variable tidak di-set. Pattern ini lebih safe daripada langsung hardcode nama collection di dalam kode.

---

## `_translate_output(text: str, prompt: str) -> str`

**Purpose:** helper function untuk menerjemahkan teks Portuguese ke English menggunakan OpenAI.

**Parameters:**
- `text: str` — teks yang akan diterjemahkan (tidak langsung dipakai di function body, sudah ter-embed di `prompt`)
- `prompt: str` — prompt lengkap yang sudah berisi teks dan instruksi terjemahan dari `TRANSLATE_PROMPT`

**Returns:** string hasil terjemahan

**Edge cases:** function ini tidak punya try/except sendiri — exception akan propagate ke caller (`search_products` atau `hybrid_search`) yang masing-masing punya error handling sendiri.

```python
def _translate_output(text: str, prompt: str) -> str:
    return openai_client.chat.completions.create(
        model="gpt-4o-mini",
        messages=[{"role": "user", "content": prompt}],
        temperature=0,
    ).choices[0].message.content
```

`temperature=0` dipakai untuk translation — translation adalah task deterministik, tidak butuh variasi kreatif. Nilai 0 menghasilkan output yang paling consistent.

Prefix underscore `_translate_output` menandakan ini adalah private helper — tidak dimaksudkan untuk dipanggil dari luar module.

---

## `search_products(query: str) -> str`

**Purpose:** mencari produk Olist yang relevan menggunakan semantic search via Qdrant. Ini adalah RAG (Retrieval-Augmented Generation) tool — mengambil data dari vector database berdasarkan kemiripan semantik, bukan keyword matching.

**Parameters:**
- `query: str` — pertanyaan atau deskripsi produk dari user

**Returns:** string berisi daftar produk relevan yang sudah diterjemahkan ke English, atau pesan error

**Edge cases:**
- Qdrant tidak menemukan hasil → return pesan "Tidak ditemukan produk yang relevan"
- Qdrant timeout atau connection error → di-catch oleh `except Exception`, return error message dengan detail
- Payload tidak punya key `metadata` → `p.get('metadata', {})` return dict kosong, akses key selanjutnya return `None` atau `'unknown'`

### Internal Steps

**Step 1 — Query Clarification**
```python
clarified = openai_client.chat.completions.create(
    model="gpt-4o-mini",
    messages=[
        {"role": "system", "content": RAG_PROMPT},
        {"role": "user", "content": query}
    ],
    temperature=0,
).choices[0].message.content
```

Query user yang conversational direformulasi menjadi search query yang lebih efektif untuk embedding. LLM diberi `RAG_PROMPT` sebagai system prompt yang menginstruksikan cara menghasilkan clarified query.

Contoh: `"rekomendasiin produk buat hadiah dong"` → `"gift products recommendations Olist Brazil"`

`temperature=0` karena clarification adalah task yang butuh konsistensi, bukan kreativitas.

**Step 2 — Embedding**
```python
embed_response = openai_client.embeddings.create(
    input=[clarified],
    model=EMBED_MODEL,
)
query_vector = embed_response.data[0].embedding
```

`clarified` (bukan `query` original) yang di-embed. Ini key dari step 1 — embedding dari clarified query menghasilkan vector yang lebih semantically representative daripada embedding dari query conversational langsung.

`input=[clarified]` — perlu dibungkus list karena API menerima batch input. `embed_response.data[0]` untuk ambil hasil pertama (dan satu-satunya).

**Step 3 — Qdrant Search**
```python
results = qdrant_client.query_points(
    collection_name=COLLECTION_NAME,
    query=query_vector,
    limit=5,
    with_payload=True,
).points
```

`query_points()` melakukan approximate nearest neighbor search — menemukan 5 vectors di collection yang paling dekat secara cosine similarity dengan `query_vector`. `with_payload=True` memastikan data payload (kategori, review score, page content) ikut dikembalikan, bukan hanya vector ID.

**Step 4 — Format Hasil**
```python
for i, hit in enumerate(results, 1):
    p = hit.payload
    metadata = p.get('metadata', {})
    category = metadata.get('Product_category') or metadata.get('product_category', 'unknown')
    review_score = metadata.get('review_score', 'N/A')

    output_lines.append(
        f"{i}. Kategori: {category}\n"
        f"   Review score: {review_score}/5\n"
        f"   Info: {p.get('page_content', '')[:300]}...\n"
    )
```

`metadata.get('Product_category') or metadata.get('product_category', 'unknown')` — double lookup dengan fallback. Ini defensive coding untuk menangani inkonsistensi naming convention di payload: beberapa point mungkin pakai `Product_category` (capital P), yang lain pakai `product_category` (lowercase). `or` operator memastikan kalau yang pertama return `None` atau empty string, yang kedua dicoba.

`page_content[:300]` — truncate ke 300 karakter untuk mencegah output yang terlalu panjang. Teks review asli bisa sangat panjang.

**Step 5 — Translation**
```python
translate_prompt = TRANSLATE_PROMPT.format(text="\n".join(output_lines))
return _translate_output("\n".join(output_lines), translate_prompt)
```

Seluruh output di-translate sekaligus dalam satu API call — lebih efisien daripada translate per produk. `TRANSLATE_PROMPT` diformat dengan teks output untuk membuat prompt lengkap yang dikirim ke `_translate_output`.

---

## `query_database(question: str) -> str`

**Purpose:** menjawab pertanyaan yang membutuhkan data terstruktur dari SQLite dengan cara menggenerate SQL query menggunakan LLM lalu mengeksekusinya.

**Parameters:**
- `question: str` — pertanyaan dalam natural language tentang data transaksi Olist

**Returns:** string berisi hasil query yang diformat sebagai teks readable, termasuk SQL yang dijalankan untuk transparency

**Edge cases:**
- LLM generate SQL yang tidak valid → `sqlite3.Error` di-catch, return error message dengan SQL yang dicoba (untuk debugging)
- Query berhasil tapi tidak ada data → return "tidak ada data yang ditemukan"
- LLM tambahkan markdown code block meskipun sudah diinstruksikan tidak → sanitization strip backticks

### Internal Steps

**Step 1 — SQL Generation**
```python
sql_prompt = SQL_PROMPT.format(
    question=question,
    DB_SCHEMA=DB_SCHEMA
)

sql_response = openai_client.chat.completions.create(
    model="gpt-4o-mini",
    messages=[{"role": "user", "content": sql_prompt}],
    temperature=0,
)
sql_query = sql_response.choices[0].message.content.strip()
```

`SQL_PROMPT` di-format dengan dua variabel: `question` (pertanyaan user) dan `DB_SCHEMA` (schema lengkap database). LLM tidak punya akses ke database — semua informasi tentang struktur data ada di prompt.

`temperature=0` untuk SQL generation — SQL adalah task deterministik, variasi output bisa menghasilkan query yang berbeda untuk pertanyaan yang sama.

**Step 2 — SQL Sanitization**
```python
sql_query = sql_query.replace("```sql", "").replace("```", "").strip()
```

Meskipun `SQL_PROMPT` sudah menginstruksikan LLM untuk tidak menambahkan markdown, LLM kadang masih melakukannya. Sanitization ini adalah backstop — memastikan backtick markdown dihapus sebelum query dieksekusi ke SQLite.

**Step 3 — Execute ke SQLite**
```python
conn = sqlite3.connect(DB_PATH)
conn.row_factory = sqlite3.Row
cursor = conn.cursor()

try:
    cursor.execute(sql_query)
    rows = cursor.fetchall()
except sqlite3.Error as sql_err:
    conn.close()
    return f"SQL error: {sql_err}\nQuery yang dicoba: {sql_query}"
finally:
    conn.close()
```

`conn.row_factory = sqlite3.Row` mengubah hasil query dari tuple menjadi Row object yang bisa diakses by column name — memudahkan formatting hasil.

Nested try/except di sini penting: `sqlite3.Error` di-catch secara spesifik (bukan `Exception` generik) dan mengembalikan SQL query yang gagal di error message. Ini membantu debugging karena Orchestrator bisa melihat SQL apa yang dicoba LLM.

`conn.close()` dipanggil di `finally` dan juga di `except` sebelum return — memastikan koneksi selalu ditutup meskipun ada error.

**Step 4 — Format Hasil**
```python
col_names = [description[0] for description in cursor.description]
result_lines = [f"Hasil query ({len(rows)} baris):\n"]

for row in rows[:10]:
    row_dict = dict(zip(col_names, row))
    line = " | ".join(f"{k}: {v}" for k, v in row_dict.items())
    result_lines.append(f"  • {line}")

result_lines.append(f"\nSQL yang dijalankan: {sql_query}")
```

`cursor.description` tersedia setelah `execute()` — berisi metadata kolom termasuk nama kolom di index 0.

`rows[:10]` — maksimal 10 baris dikirim ke Orchestrator. Ini membatasi token usage kalau query return banyak baris.

SQL yang dijalankan di-append di akhir output — ini intentional untuk transparency. Orchestrator (dan akhirnya user) bisa melihat query apa yang dieksekusi, membantu validasi bahwa LLM generate query yang benar.

---

## `hybrid_search(question: str) -> str`

**Purpose:** menjawab pertanyaan yang membutuhkan kombinasi filter data terstruktur dari SQLite dan pencarian semantik di Qdrant. SQL dipakai bukan untuk menjawab pertanyaan, tapi untuk mengekstrak kategori produk yang kemudian dipakai sebagai filter di Qdrant.

**Parameters:**
- `question: str` — pertanyaan yang mengandung elemen struktural (lokasi, kategori) sekaligus elemen semantik (review, rekomendasi)

**Returns:** string berisi produk relevan yang sudah difilter dan diterjemahkan, atau pesan error

**Edge cases:**
- SQL gagal execute → fallback ke `search_products` biasa tanpa filter
- SQL berhasil tapi tidak ada kategori yang bisa diekstrak → Qdrant search tanpa filter (unfiltered)
- Qdrant tidak menemukan hasil dengan filter → return pesan "tidak ditemukan"

### Internal Steps

**Step 1 — SQL untuk Extract Kategori**
```python
sql_prompt = HYBRID_SQL_PROMPT.format(
    question=question,
    DB_SCHEMA=DB_SCHEMA
)

sql_response = openai_client.chat.completions.create(...)
sql_query = sql_response.choices[0].message.content.strip()
sql_query = sql_query.replace("```sql", "").replace("```", "").strip()
```

`HYBRID_SQL_PROMPT` berbeda dari `SQL_PROMPT` — LLM diinstruksikan untuk hanya menghasilkan `SELECT DISTINCT product_category_name_english` dengan `LIMIT 10`. Tujuannya bukan menjawab pertanyaan, hanya mendapatkan daftar kategori yang relevan.

**Step 2 — Execute SQL + Extract Kategori**
```python
try:
    cursor.execute(sql_query)
    rows = cursor.fetchall()
except sqlite3.Error as e:
    conn.close()
    return search_products.invoke({"query": question})
conn.close()

categories = set()
for row in rows:
    row_dict = dict(zip([d[0] for d in cursor.description], row))
    if "product_category_name_english" in row_dict and row_dict["product_category_name_english"]:
        categories.add(row_dict["product_category_name_english"])
```

**Fallback di `except`:** kalau SQL gagal, langsung delegate ke `search_products` — memberikan hasil semantik tanpa filter daripada return error. Ini yang membuat hybrid search gracefully degrade.

`categories` menggunakan `set()` bukan `list()` untuk otomatis deduplicate — kalau SQL return kategori yang sama lebih dari sekali, hanya satu instance yang masuk ke filter Qdrant.

Pengecekan `row_dict["product_category_name_english"]` — kalau nilai adalah `None` atau empty string, tidak dimasukkan ke `categories`. Filter dengan nilai null akan menghasilkan Qdrant search yang tidak benar.

**Step 3 — Query Clarification untuk Embedding**
```python
clarified = openai_client.chat.completions.create(
    model="gpt-4o-mini",
    messages=[
        {"role": "system", "content": HYBRID_RAG_PROMPT},
        {"role": "user", "content": question}
    ],
    temperature=0,
).choices[0].message.content
```

Sama seperti di `search_products` — query user direformulasi sebelum di-embed. Menggunakan `HYBRID_RAG_PROMPT` (bukan `RAG_PROMPT`) yang sudah disesuaikan untuk konteks hybrid search.

**Step 4 — Embed + Qdrant Search dengan Filter**
```python
embed_response = openai_client.embeddings.create(
    input=[clarified],
    model=EMBED_MODEL,
)
query_vector = embed_response.data[0].embedding

if categories:
    search_filter = Filter(
        must=[
            FieldCondition(
                key="metadata.Product_category",
                match=MatchAny(any=list(categories)),
            )
        ]
    )
    results = qdrant_client.query_points(
        collection_name=COLLECTION_NAME,
        query=query_vector,
        query_filter=search_filter,
        limit=5,
        with_payload=True,
    ).points
else:
    results = qdrant_client.query_points(
        collection_name=COLLECTION_NAME,
        query=query_vector,
        limit=5,
        with_payload=True,
    ).points
```

`if categories` memisahkan dua path eksekusi:
- **Ada kategori** → `Filter` dibangun dengan `FieldCondition` + `MatchAny`. Qdrant hanya melakukan nearest neighbor search di dalam subset points yang `metadata.Product_category`-nya ada di list `categories`.
- **Tidak ada kategori** → fallback ke unfiltered search, identik dengan `search_products`.

`MatchAny(any=list(categories))` — `categories` dikonversi dari `set` ke `list` karena `MatchAny` expects list.

`must` di dalam `Filter` artinya kondisi bersifat AND — semua kondisi harus terpenuhi. Kalau ada beberapa `FieldCondition` di `must`, semuanya harus match.

**Step 5 — Format + Translation**
```python
output_lines = [f"Found {len(results)} relevant products (filtered):\n"]
for i, hit in enumerate(results, 1):
    p = hit.payload
    metadata = p.get("metadata", {})
    category = metadata.get("Product_category") or metadata.get("product_category", "unknown")
    review_score = metadata.get("review_score", "N/A")
    output_lines.append(
        f"{i}. Kategori: {category}\n"
        f"   Review score: {review_score}/5\n"
        f"   Info: {p.get('page_content', '')[:300]}...\n"
    )
translate_prompt = TRANSLATE_PROMPT.format(text="\n".join(output_lines))
return _translate_output("\n".join(output_lines), translate_prompt)
```

Identik dengan formatting di `search_products` — konsistensi output format memudahkan Orchestrator memproses hasil dari kedua tool.

---

## Perbandingan LLM Calls per Tool

| Tool | LLM Call | Model | Temperature | Tujuan |
|---|---|---|---|---|
| `search_products` | 1 | gpt-4o-mini | 0 | Query clarification |
| `search_products` | 2 | gpt-4o-mini | 0 | Translation |
| `query_database` | 1 | gpt-4o-mini | 0 | SQL generation |
| `hybrid_search` | 1 | gpt-4o-mini | 0 | SQL generation |
| `hybrid_search` | 2 | gpt-4o-mini | 0 | Query clarification |
| `hybrid_search` | 3 | gpt-4o-mini | 0 | Translation |

`hybrid_search` melakukan 3 LLM calls — paling mahal dari ketiga tools. Ini trade-off yang disengaja: akurasi lebih tinggi (filter SQL + semantic search) dengan biaya latency dan token yang lebih besar.

Semua LLM calls menggunakan `temperature=0` — seluruh pipeline di tools adalah task deterministik (clarification, SQL generation, translation) yang tidak butuh variasi output.

---

## Dependency Graph

```
tools.py
  ├── openai.OpenAI                  (embedding + completion)
  ├── qdrant_client.QdrantClient     (vector search)
  ├── sqlite3                        (relational query)
  ├── langchain.tools.tool           (@tool decorator)
  ├── qdrant_client.models
  │     ├── Filter
  │     ├── FieldCondition
  │     └── MatchAny
  └── agents.prompt
        ├── rag_prompt
        │     ├── RAG_PROMPT
        │     └── TRANSLATE_PROMPT
        ├── sql_prompt
        │     ├── SQL_PROMPT
        │     └── DB_SCHEMA
        └── hybrid_prompt
              ├── HYBRID_SQL_PROMPT
              └── HYBRID_RAG_PROMPT
```
