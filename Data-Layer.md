# Data Layer

## Overview

Sistem ini menggunakan **dua data store yang berbeda** dengan peran yang saling melengkapi:

| Data Store | Teknologi | Jenis Data | Diakses oleh |
|---|---|---|---|
| Relational DB | SQLite (`olist.db`) | Data terstruktur: transaksi, order, seller, customer | `query_database`, `hybrid_search` |
| Vector DB | Qdrant Cloud | Data semantik: review produk, kategori, embedding | `search_products`, `hybrid_search` |

Pemisahan ini bukan kebetulan — ini keputusan desain yang mencerminkan sifat data yang berbeda dan jenis pertanyaan yang perlu dijawab.

```
Pertanyaan struktural          Pertanyaan semantik
"berapa total order 2017?"     "produk mana yang reviewnya bagus?"
         ↓                               ↓
      SQLite                           Qdrant
   (exact match,                  (similarity search,
    aggregation,                   embedding-based,
    JOIN antar tabel)              nearest neighbor)
```

---

## SQLite — `olist.db`

### Kenapa SQLite?

Dataset Olist adalah static dataset dari Kaggle — tidak ada data baru yang masuk secara real-time. Untuk use case read-heavy dengan dataset yang tidak berubah, SQLite lebih dari cukup:

- Tidak perlu server terpisah — database adalah satu file `.db`
- Zero configuration — tidak ada service yang perlu dijalankan
- Performa cukup untuk dataset skala Olist (~100k orders)
- Cocok untuk deployment single-instance

Trade-off: tidak scalable untuk concurrent writes atau dataset yang terus berkembang. Untuk production dengan data real-time, PostgreSQL atau MySQL lebih appropriate.

### Schema

Dataset Olist terdiri dari 6 tabel yang saling berelasi:

```
customers ──────────────────────────────┐
  customer_id (PK)                      │
  customer_unique_id                    │
  customer_zip_code_prefix              │
  customer_city                         │
  customer_state                        │
                                        │
orders ─────────────────────────────────┤
  order_id (PK)                         │
  customer_id (FK → customers)  ────────┘
  order_status
  order_purchase_timestamp
  order_approved_at
  order_delivered_carrier_date
  order_delivered_customer_date
  order_estimated_delivery_date
  status_delivered
  order_category_status
       │
       ├──────────────────────────────────────────┐
       │                                          │
order_items ──────────────────────────────┐   payments
  order_id (FK → orders)                  │     order_id (FK → orders)
  order_item_id                           │     payment_id (PK)
  product_id (FK → product) ──────────┐  │     payment_sequential
  seller_id (FK → seller) ──────────┐ │  │     payment_type
  shipping_limit_date               │ │  │     payment_installments
  price                             │ │  │     payment_value
  freight_value                     │ │  │
  total_price                       │ │  │
  shipping_category                 │ │  │
                                    │ │  │
product ◄───────────────────────────┘ │  │
  product_id (PK)                      │  │
  product_category_name                │  │
  product_category_name_english        │  │
  product_photos_qty                   │  │
  product_weight_g                     │  │
  product_length_cm                    │  │
  product_height_cm                    │  │
  product_width_cm                     │  │
  product_volume                       │  │
  weight_category                      │  │
                                       │  │
seller ◄───────────────────────────────┘  │
  seller_id (PK)                          │
  seller_zip_code_prefix                  │
  seller_city                             │
  seller_state                            │
```

### Relationships

```
orders.order_id        = order_items.order_id = payments.order_id
order_items.product_id = product.product_id
order_items.seller_id  = seller.seller_id
orders.customer_id     = customers.customer_id
```

`order_items` adalah **junction table** yang menghubungkan hampir semua entitas utama — setiap query yang melibatkan lebih dari dua tabel hampir selalu melewati `order_items`.

### Kolom Penting yang Perlu Diperhatikan

**`product_category_name` vs `product_category_name_english`**

Dataset asli Olist menyimpan kategori produk dalam bahasa Portuguese (`product_category_name`). Kolom `product_category_name_english` adalah hasil translation yang sudah ada di dataset. SQL prompt secara eksplisit mewajibkan penggunaan kolom English:

```
- Always use product_category_name_english instead of product_category_name
```

**`order_purchase_timestamp` (TEXT, bukan DATE)**

SQLite tidak punya tipe data DATE native — timestamp disimpan sebagai TEXT dalam format `YYYY-MM-DD HH:MM:SS`. Implikasinya: filtering berdasarkan tahun atau bulan harus menggunakan `strftime()`:

```sql
-- Benar (SQLite)
WHERE strftime('%Y', order_purchase_timestamp) = '2017'

-- Salah (MySQL/PostgreSQL syntax, tidak jalan di SQLite)
WHERE YEAR(order_purchase_timestamp) = 2017
```

Ini kenapa SQL prompt secara eksplisit melarang `YEAR()` dan mewajibkan `strftime()`.

**`review_score` — Tidak Ada di SQLite**

Ini keputusan desain yang paling kritis: **review score tidak disimpan di SQLite**. Data ulasan pelanggan sepenuhnya ada di Qdrant sebagai bagian dari vector payload. Konsekuensinya:

- Query seperti "produk dengan rating tertinggi" **tidak bisa dijawab dengan SQL**
- Orchestrator prompt secara eksplisit melarang `query_database` untuk pertanyaan review
- Semua pertanyaan tentang review, rating, atau ulasan harus melalui `search_products` atau `hybrid_search`

Alasan pemisahan ini dibahas di bagian Qdrant di bawah.

### Contoh Query yang Dihasilkan

**Pertanyaan:** "kategori produk apa yang paling banyak terjual di 2018?"

```sql
SELECT p.product_category_name_english,
       COUNT(oi.order_item_id) AS total_sold
FROM order_items oi
JOIN product p ON oi.product_id = p.product_id
JOIN orders o ON oi.order_id = o.order_id
WHERE strftime('%Y', o.order_purchase_timestamp) = '2018'
GROUP BY p.product_category_name_english
ORDER BY total_sold DESC
LIMIT 10
```

---

## Qdrant — Vector Database

### Collection: `olist_data_3`

Nama collection dikonfigurasi via environment variable:
```
QDRANT_COLLECTION=olist_data_3
```

### Kenapa Data Review Ada di Qdrant, Bukan SQLite?

Review pelanggan adalah **unstructured text** — kalimat panjang dalam bahasa natural yang mengekspresikan opini, pengalaman, dan perasaan. Ada dua cara untuk menyimpan dan mencari data seperti ini:

**Opsi 1: Simpan di SQLite, cari dengan LIKE**
```sql
WHERE review_comment LIKE '%bagus%' OR review_comment LIKE '%recommended%'
```
Masalah: keyword matching tidak menangkap semantic similarity. Query "produk berkualitas" tidak akan match review yang bilang "barangnya oke banget, worth it" meskipun maknanya sama.

**Opsi 2: Simpan di Qdrant sebagai vector embedding**
```
"barangnya oke banget, worth it" → embedding → [0.23, -0.41, 0.87, ...]
"produk berkualitas"             → embedding → [0.21, -0.38, 0.91, ...]
                                              ↑ cosine similarity tinggi → match
```

Vector embedding menangkap makna semantik, bukan hanya kecocokan keyword. Ini yang membuat `search_products` bisa menemukan produk relevan meskipun user menggunakan phrasing yang sama sekali berbeda dari teks review aslinya.

### Embedding Model

```python
EMBED_MODEL = "text-embedding-3-small"
```

`text-embedding-3-small` dari OpenAI menghasilkan vector 1536 dimensi. Dipilih karena:
- Lebih murah dari `text-embedding-3-large`
- Performa cukup untuk retrieval task di dataset skala ini
- Latency lebih rendah

### Payload Structure

Setiap point di Qdrant memiliki struktur:

```json
{
  "id": "uuid-point-id",
  "vector": [0.23, -0.41, 0.87, ...],
  "payload": {
    "page_content": "teks review pelanggan dalam Portuguese + informasi produk",
    "metadata": {
      "Product_category": "electronics",
      "review_score": 4.5
    }
  }
}
```

**`page_content`** — teks yang di-embed menjadi vector. Berisi kombinasi review pelanggan dan informasi produk dalam bahasa Portuguese (bahasa asli dataset Olist).

**`metadata.Product_category`** — nama kategori dalam English. Dipakai sebagai filter key di `hybrid_search`:
```python
FieldCondition(
    key="metadata.Product_category",
    match=MatchAny(any=list(categories))
)
```

**`metadata.review_score`** — rata-rata skor review (skala 1–5). Ditampilkan di output `search_products` dan `hybrid_search`.

### Pencarian di Qdrant

**Pure semantic search** (`search_products`):
```python
results = qdrant_client.query_points(
    collection_name=COLLECTION_NAME,
    query=query_vector,       # vector hasil embed query user
    limit=5,
    with_payload=True,
).points
```

**Filtered semantic search** (`hybrid_search`):
```python
results = qdrant_client.query_points(
    collection_name=COLLECTION_NAME,
    query=query_vector,
    query_filter=Filter(must=[
        FieldCondition(
            key="metadata.Product_category",
            match=MatchAny(any=["electronics", "computers_accessories"])
        )
    ]),
    limit=5,
    with_payload=True,
).points
```

Perbedaannya hanya ada tidaknya `query_filter` — filter ini memastikan nearest neighbor search hanya dilakukan di dalam subset points yang kategorinya match, bukan di seluruh collection.

---

## Kenapa Dua Data Store, Bukan Satu?

Pertanyaan yang wajar: kenapa tidak simpan semua di Qdrant saja, atau semua di SQLite?

**Kalau semua di SQLite:**
- Data review jadi tidak bisa dicari secara semantik
- Pertanyaan seperti "produk yang direkomendasikan untuk hadiah" tidak bisa dijawab
- Harus pakai keyword matching yang terbatas

**Kalau semua di Qdrant:**
- Aggregation (SUM, COUNT, AVG, GROUP BY) tidak bisa dilakukan di vector database
- Pertanyaan seperti "total revenue 2017" atau "seller dengan order terbanyak" tidak bisa dijawab
- Qdrant tidak dirancang untuk relational queries

**Dengan dua data store:**
- SQLite menangani pertanyaan struktural dengan SQL yang powerful
- Qdrant menangani pertanyaan semantik dengan embedding similarity
- `hybrid_search` mengkombinasikan keduanya untuk pertanyaan yang butuh keduanya

Ini adalah pola yang umum disebut sebagai **polyglot persistence** — menggunakan teknologi penyimpanan yang paling sesuai untuk jenis data dan access pattern masing-masing, alih-alih memaksakan satu teknologi untuk semua kebutuhan.

---

## Data Flow Summary

```
Dataset Olist (Kaggle)
         │
         ├─── Data terstruktur ──────────► SQLite (olist.db)
         │    (orders, products,              6 tabel, relational
         │     sellers, customers,            diakses via SQL
         │     payments, order_items)
         │
         └─── Data review + kategori ───► Qdrant Cloud
              (review text, review_score,    collection: olist_data_3
               product_category)             diakses via vector similarity
                    │
                    ▼
              OpenAI Embeddings
              (text-embedding-3-small)
                    │
                    ▼
              Vector [1536 dim]
              disimpan sebagai point
              di Qdrant collection
```
