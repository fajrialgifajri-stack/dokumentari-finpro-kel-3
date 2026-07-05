# Agent & Tools

## Overview

Sistem ini memiliki **3 specialized tools** yang masing-masing bertanggung jawab atas satu jenis data retrieval. Tools dipanggil oleh Orchestrator melalui ReAct loop — LLM yang memutuskan tool mana yang dipanggil berdasarkan intent query user.

Setiap tool adalah `@tool` decorated function dari LangChain, yang membuat mereka bisa di-bind ke LLM sebagai callable functions via `llm.bind_tools()`.

```python
tools          = [search_products, query_database, hybrid_search]
llm_with_tools = llm.bind_tools(tools, tool_choice="auto")
```

`tool_choice="auto"` artinya LLM bebas memilih tool mana yang dipanggil, bisa lebih dari satu sekaligus, atau tidak sama sekali (langsung return final answer).

---

## Tool Routing Decision

Sebelum masuk ke detail tiap tool, penting dipahami bagaimana LLM memutuskan tool mana yang dipanggil. Keputusan ini dikendalikan oleh `ORCHESTRATOR_PROMPT` yang berisi routing rules eksplisit:

| Intent Query | Tool | Alasan |
|---|---|---|
| Rekomendasi produk, kategori, use case | `search_products` | Butuh semantic understanding |
| Review, rating, ulasan pelanggan | `search_products` | Review data ada di Qdrant, **bukan** SQLite |
| Angka, total, revenue, statistik | `query_database` | Data terstruktur → SQL |
| "berapa", "terbanyak", "tertinggi" (non-review) | `query_database` | Aggregation query |
| Seller + lokasi + review/rekomendasi | `hybrid_search` | Butuh filter SQL + semantic search |
| Pertanyaan yang butuh dua jenis data | Kedua tool dipanggil | LLM bisa parallel tool call |

**Catatan penting:** `review_score` dan data ulasan pelanggan **hanya ada di Qdrant**, tidak di SQLite. Routing rules di orchestrator prompt secara eksplisit melarang `query_database` untuk pertanyaan tentang review — ini salah satu keputusan desain yang paling kritis di sistem ini.

---

## Tool 1 — `search_products` (RAG Agent)

**Kapan dipanggil:** pertanyaan tentang rekomendasi produk, kategori, review, rating, atau ulasan pelanggan.

### Cara Kerja

```
Query user
    ↓
1. Query Clarification (LLM)
   RAG_PROMPT → LLM reformulasi query menjadi
   search query yang lebih efektif untuk embedding
    ↓
2. Embedding
   clarified query → text-embedding-3-small → vector [1536 dim]
    ↓
3. Semantic Search (Qdrant)
   vector → query_points(collection="olist_data_3", limit=5)
    ↓
4. Format hasil
   extract payload: category, review_score, page_content
    ↓
5. Translation (LLM)
   TRANSLATE_PROMPT → terjemahkan Portuguese → English
    ↓
Return hasil ke Orchestrator
```

### Kenapa Ada Query Clarification?

Query user seringkali ambigu atau terlalu conversational untuk dijadikan embedding langsung. Contoh:

| Query User | Setelah Clarification |
|---|---|
| "rekomendasiin dong produk buat hadiah" | "gift products recommendations Olist Brazil" |
| "yang reviewnya bagus" | "highly rated products positive customer reviews" |
| "elektronik murah" | "affordable electronics low price category" |

Clarification meningkatkan kualitas embedding karena query menjadi lebih semantically dense — lebih banyak signal, lebih sedikit noise.

### Payload Structure di Qdrant

Setiap point di Qdrant collection `olist_data_3` memiliki struktur payload:

```json
{
  "page_content": "teks review dan deskripsi produk dalam Portuguese",
  "metadata": {
    "Product_category": "electronics",
    "review_score": 4.5
  }
}
```

### Contoh Input / Output

**Input:**
```
"rekomendasikan produk dengan review terbaik di kategori elektronik"
```

**Output:**
```
Ditemukan 5 produk relevan:

1. Kategori: electronics
   Review score: 4.8/5
   Info: Product with excellent customer satisfaction, fast delivery,
   good build quality reported by multiple buyers...

2. Kategori: computers_accessories
   Review score: 4.6/5
   Info: ...
```

---

## Tool 2 — `query_database` (SQL Agent)

**Kapan dipanggil:** pertanyaan yang membutuhkan data terstruktur — angka, total, rata-rata, ranking, statistik transaksi.

### Cara Kerja

```
Question user
    ↓
1. SQL Generation (LLM)
   SQL_PROMPT + DB_SCHEMA + question → LLM generate raw SQL query
    ↓
2. SQL Sanitization
   strip markdown code blocks (```sql ... ```)
    ↓
3. Execute ke SQLite
   sqlite3.connect(olist.db) → cursor.execute(sql) → fetchall()
    ↓
4. Format hasil
   max 10 baris, format "key: value | key: value"
   append SQL query yang dijalankan (untuk transparency/debugging)
    ↓
Return hasil ke Orchestrator
```

### Kenapa LLM Generate SQL, Bukan Hardcoded Query?

Pertanyaan user bisa sangat bervariasi phrasing-nya:
- "berapa total order tahun 2017?" 
- "order di 2017 ada berapa?"
- "jumlah transaksi selama tahun 2017"

Ketiganya butuh SQL yang sama tapi phrasing-nya berbeda. Hardcoded query tidak bisa handle variasi ini. LLM bisa menangkap intent dan generate SQL yang tepat untuk semua variasi tersebut.

### DB Schema yang Dipass ke LLM

LLM tidak punya akses langsung ke database — schema di-pass sebagai string di dalam prompt (`DB_SCHEMA`). Schema mencakup 6 tabel:

| Tabel | Isi |
|---|---|
| `customers` | Data customer: ID, kota, state |
| `product` | Data produk: ID, kategori, dimensi, berat |
| `seller` | Data seller: ID, kota, state |
| `orders` | Data order: status, timestamp |
| `payments` | Data pembayaran: tipe, nilai |
| `order_items` | Join table: product + seller + order + harga |

Relationships eksplisit juga dipass di prompt agar LLM bisa generate JOIN yang benar.

### Safeguards di SQL Generation

Beberapa rules di `SQL_PROMPT` untuk mencegah query yang salah:

- Gunakan `strftime('%Y', order_purchase_timestamp)` untuk filter tahun — bukan `YEAR()` karena SQLite tidak support fungsi tersebut
- Selalu gunakan `product_category_name_english` bukan `product_category_name` (yang masih Portuguese)
- Default `LIMIT 10` kecuali pertanyaan minta count/sum/avg spesifik
- Text comparison pakai `LOWER()` + `LIKE '%...%'` untuk case-insensitive

### Contoh Input / Output

**Input:**
```
"berapa total revenue dari kategori electronics di tahun 2018?"
```

**Generated SQL:**
```sql
SELECT SUM(oi.price) AS total_revenue
FROM order_items oi
JOIN product p ON oi.product_id = p.product_id
JOIN orders o ON oi.order_id = o.order_id
WHERE LOWER(p.product_category_name_english) LIKE '%electronics%'
AND strftime('%Y', o.order_purchase_timestamp) = '2018'
```

**Output:**
```
Hasil query (1 baris):
  • total_revenue: 485234.50

SQL yang dijalankan: SELECT SUM(oi.price) AS total_revenue FROM ...
```

---

## Tool 3 — `hybrid_search` (Hybrid Agent)

**Kapan dipanggil:** pertanyaan yang butuh kombinasi filter data terstruktur (SQL) **dan** pencarian semantik (RAG) — biasanya melibatkan lokasi seller, kategori spesifik, sekaligus kualitas review.

### Cara Kerja

```
Question user
    ↓
Step 1 — SQL untuk extract filter context
   HYBRID_SQL_PROMPT → LLM generate SQL
   → execute ke SQLite
   → extract product_category_name_english dari hasil
    ↓
Step 2 — Build Qdrant filter dari kategori SQL
   categories = {"electronics", "computers_accessories", ...}
   → FieldCondition(key="metadata.Product_category", match=MatchAny(any=categories))
    ↓
Step 3 — Query Clarification (LLM)
   HYBRID_RAG_PROMPT → reformulasi query untuk embedding
    ↓
Step 4 — Embed clarified query
   text-embedding-3-small → vector
    ↓
Step 5 — Qdrant search WITH filter
   query_points(query=vector, query_filter=filter, limit=5)
    ↓
Step 6 — Format + Translation
   → Return hasil ke Orchestrator
```

### Ini yang Membuat Hybrid Search "Genuine"

Perbedaan fundamental dengan sekadar "panggil dua tool":

**Approach naive (bukan ini):**
```
SQL → dapat angka → RAG → dapat rekomendasi → gabungkan di LLM
```

**Hybrid search yang diimplementasikan:**
```
SQL → dapat KATEGORI → pakai kategori sebagai FILTER di Qdrant → RAG search dalam ruang yang sudah dipersempit
```

SQL tidak dipakai untuk menjawab pertanyaan — SQL dipakai untuk **mempersempit search space** di Qdrant. Hasilnya: semantic search yang lebih presisi karena hanya mencari di dalam kategori yang relevan secara struktural.

### Fallback Mechanism

Ada dua fallback yang diimplementasikan:

1. **SQL gagal execute** → langsung fallback ke `search_products` biasa (tanpa filter)
2. **SQL berhasil tapi tidak ada kategori** → Qdrant search tanpa filter (unfiltered semantic search)

Ini memastikan tool selalu return sesuatu yang useful, bahkan kalau salah satu step-nya gagal.

### Contoh Input / Output

**Input:**
```
"produk elektronik dari seller São Paulo yang reviewnya bagus"
```

**SQL yang di-generate:**
```sql
SELECT DISTINCT p.product_category_name_english
FROM product p
JOIN order_items oi ON p.product_id = oi.product_id
JOIN seller s ON oi.seller_id = s.seller_id
WHERE LOWER(s.seller_city) LIKE '%são paulo%'
AND LOWER(p.product_category_name_english) LIKE '%electron%'
LIMIT 10
```

**Kategori hasil SQL:** `{"electronics", "computers_accessories"}`

**Qdrant filter yang dipakai:**
```python
Filter(must=[
    FieldCondition(
        key="metadata.Product_category",
        match=MatchAny(any=["electronics", "computers_accessories"])
    )
])
```

**Output:**
```
Found 5 relevant products (filtered):

1. Kategori: electronics
   Review score: 4.7/5
   Info: High quality electronics seller based in São Paulo,
   customers report fast shipping and excellent packaging...
```

---

## Perbandingan Ketiga Tools

| Aspek | `search_products` | `query_database` | `hybrid_search` |
|---|---|---|---|
| Data source | Qdrant only | SQLite only | SQLite + Qdrant |
| Query type | Semantic / unstructured | Structured / aggregation | Filtered semantic |
| LLM calls | 2 (clarify + translate) | 1 (generate SQL) | 3 (SQL + clarify + translate) |
| Latency | Medium | Low | High |
| Best for | Review, rekomendasi, kategori | Angka, statistik, ranking | Lokasi + review + kategori |
| Fallback | — | — | `search_products` |
