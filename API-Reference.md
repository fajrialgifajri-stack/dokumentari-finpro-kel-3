# API Reference

## Overview

API dibangun dengan **FastAPI** dan berjalan di `http://localhost:8000`. Tersedia 3 endpoint yang masing-masing punya tanggung jawab spesifik: health check, chat, dan session management.

Base URL:
```
http://localhost:8000
```

Auto-generated interactive docs tersedia di:
```
http://localhost:8000/docs      ← Swagger UI
http://localhost:8000/redoc     ← ReDoc
```

---

## Endpoints

### GET `/health`

Cek apakah API sedang berjalan.

**Request:** tidak ada body

**Response `200 OK`:**
```json
{
  "status": "ok",
  "service": "Olist AI Assistant"
}
```

**Kapan dipakai:** health check sebelum menjalankan test suite, monitoring, atau sebelum Streamlit mulai kirim request.

---

### POST `/chat`

Main endpoint — kirim pesan ke chatbot dan terima jawaban.

**Request Body:**
```json
{
  "message": "rekomendasikan produk elektronik dengan review bagus",
  "session_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
}
```

| Field | Tipe | Required | Keterangan |
|---|---|---|---|
| `message` | `string` | ✅ | Pertanyaan user. Min 1 char, max 500 char. |
| `session_id` | `string (UUID v4)` | ❌ | ID sesi untuk memory. Kalau tidak dikirim, server generate UUID baru. |

**Response `200 OK`:**
```json
{
  "answer": "Berikut rekomendasi produk elektronik berdasarkan review pelanggan:\n\n**Produk 1**\n- Kategori: electronics\n- Rating: 4.8/5 ...",
  "session_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
}
```

| Field | Tipe | Keterangan |
|---|---|---|
| `answer` | `string` | Jawaban chatbot dalam bahasa yang sama dengan pertanyaan |
| `session_id` | `string (UUID v4)` | Session ID yang dipakai — berguna kalau client tidak kirim session_id dan perlu tahu UUID yang di-generate server |

**Kenapa `session_id` dikembalikan di response?**

Kalau client tidak mengirim `session_id`, server generate UUID baru. UUID ini dikembalikan di response agar client bisa menyimpannya dan mengirimnya di request berikutnya — sehingga conversation history tetap terjaga di sesi yang sama.

---

### DELETE `/session/{session_id}`

Hapus conversation history untuk sesi tertentu. Dipanggil saat user klik tombol "New Chat" di Streamlit.

**Path Parameter:**

| Parameter | Tipe | Keterangan |
|---|---|---|
| `session_id` | `string (UUID v4)` | ID sesi yang ingin dihapus |

**Response `200 OK`:**
```json
{
  "status": "deleted",
  "session_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
}
```

**Catatan:** Menghapus session yang tidak ada (UUID valid tapi tidak ada di memory) tetap return `200` — ini by design karena dari sisi client, hasilnya sama: session tersebut tidak ada.

---

## Error Responses

### `400 Bad Request`

Session ID tidak valid saat DELETE.

```json
{
  "detail": "session_id tidak valid."
}
```

Triggered oleh: `DELETE /session/bukan-uuid-valid`

---

### `422 Unprocessable Entity`

Validasi input gagal di Pydantic. Terjadi untuk:
- Message kosong atau hanya whitespace
- Message melebihi 500 karakter
- `session_id` bukan format UUID yang valid

```json
{
  "detail": [
    {
      "type": "value_error",
      "loc": ["body", "message"],
      "msg": "Value error, Message terlalu panjang. Maksimal 500 karakter (sekarang 501 karakter).",
      "input": "aaaa....(501 chars)"
    }
  ]
}
```

---

### `429 Too Many Requests`

Rate limit terlampaui — lebih dari 20 request per menit untuk satu session.

```json
{
  "detail": "Terlalu banyak request. Maksimal 20 pesan per menit."
}
```

Client harus menunggu sebelum mengirim request berikutnya. Tidak ada `Retry-After` header karena implementasi rate limiter menggunakan sliding window in-memory.

---

### `500 Internal Server Error`

Unhandled exception di server. Stack trace tidak pernah di-expose ke client.

```json
{
  "detail": "Terjadi kesalahan internal. Silakan coba lagi."
}
```

---

## Request & Response Schema

### `ChatRequest`

```python
class ChatRequest(BaseModel):
    message: str        # 1–500 karakter, wajib
    session_id: str | None = None   # UUID v4, opsional
```

Validasi dijalankan otomatis oleh Pydantic sebelum request menyentuh handler function. Kalau validasi gagal, FastAPI langsung return `422` tanpa memanggil agent.

### `ChatResponse`

```python
class ChatResponse(BaseModel):
    answer: str         # jawaban dari agent
    session_id: str     # UUID sesi yang dipakai
```

---

## Session Behavior

Session di sistem ini adalah **in-memory sliding window** dengan kapasitas 10 pesan terakhir (5 turn: 5 human + 5 AI).

```
Session lifecycle:

POST /chat (tanpa session_id)
  → server generate UUID baru
  → session dibuat di memory
  → UUID dikembalikan di response

POST /chat (dengan session_id yang sama)
  → history dari session sebelumnya dipakai sebagai context
  → response mempertimbangkan conversation sebelumnya

DELETE /session/{session_id}
  → history dihapus dari memory
  → session berikutnya dengan UUID baru = fresh start
```

**Implikasi penting:** karena session disimpan in-memory (bukan database), semua session hilang kalau server restart. Ini trade-off yang disengaja untuk kesederhanaan deployment — tidak perlu external storage untuk session.

---

## Rate Limiting Detail

| Parameter | Value |
|---|---|
| Limit | 20 request per menit |
| Window | Sliding (bukan fixed) |
| Scope | Per `session_id` |
| Header response saat limit | `429 Too Many Requests` |
| Reset | Otomatis setelah 60 detik dari request pertama di window |

Rate limit dihitung per `session_id` — bukan per IP. Artinya satu user bisa bypass dengan menggunakan session_id berbeda setiap request. Ini diketahui sebagai limitasi dari implementasi saat ini; mitigasi yang lebih robust membutuhkan IP-based rate limiting atau authentication layer.

---

## CORS Policy

API hanya menerima request dari origin berikut:

| Origin | Keterangan |
|---|---|
| `http://localhost:8501` | Streamlit default port |
| `http://127.0.0.1:8501` | Streamlit via loopback |

Request dari origin lain akan ditolak oleh browser di level network sebelum sampai ke server.

Methods yang diizinkan: `GET`, `POST`, `DELETE`
Headers yang diizinkan: `Content-Type`

---

## Contoh Penggunaan

### curl

```bash
# Health check
curl http://localhost:8000/health

# Chat tanpa session_id (server generate UUID)
curl -X POST http://localhost:8000/chat \
  -H "Content-Type: application/json" \
  -d '{"message": "berapa total order di tahun 2017?"}'

# Chat dengan session_id (lanjut conversation sebelumnya)
curl -X POST http://localhost:8000/chat \
  -H "Content-Type: application/json" \
  -d '{
    "message": "dan di tahun 2018?",
    "session_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
  }'

# Hapus session
curl -X DELETE http://localhost:8000/session/a1b2c3d4-e5f6-7890-abcd-ef1234567890
```

### Python (httpx)

```python
import httpx

BASE_URL = "http://localhost:8000"

# Mulai conversation baru
r = httpx.post(f"{BASE_URL}/chat", json={
    "message": "rekomendasikan produk elektronik"
})
data = r.json()
session_id = data["session_id"]   # simpan untuk request berikutnya
print(data["answer"])

# Lanjut conversation
r = httpx.post(f"{BASE_URL}/chat", json={
    "message": "yang harganya di bawah R$ 100?",
    "session_id": session_id
})
print(r.json()["answer"])

# New chat — hapus history
httpx.delete(f"{BASE_URL}/session/{session_id}")
```

---

## Running the API

```bash
# Development (dengan auto-reload)
uvicorn api.main:app --reload --port 8000

# Production (tanpa reload, workers lebih dari 1 tidak disarankan
# karena rate limiter in-memory tidak shared antar workers)
uvicorn api.main:app --host 0.0.0.0 --port 8000 --workers 1
```

**Catatan workers:** rate limiter menggunakan in-memory dictionary. Kalau dijalankan dengan `--workers > 1`, setiap worker punya instance rate limiter sendiri — rate limit per session menjadi tidak akurat (bisa lolos hingga `20 × workers` request per menit). Untuk production multi-worker, rate limiter perlu diganti dengan Redis-based solution.
