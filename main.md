# Technical Documentation — `api/main.py`

## Overview

`main.py` adalah entry point dari seluruh sistem — semua request dari Streamlit masuk melalui file ini sebelum diteruskan ke Orchestrator. File ini bertanggung jawab atas transport layer: validasi input, rate limiting, CORS, dan error handling.

**Dependencies utama:**
- `fastapi` — web framework
- `pydantic` — input validation via `BaseModel` dan `field_validator`
- `threading` — thread-safe rate limiter
- `uuid` — UUID generation dan validation
- `agents.orchestrator` — `run()` dan `delete_session()` yang dipanggil dari endpoint

---

## Module-level Setup

```python
app = FastAPI(
    title="Olist E-commerce AI Assistant",
    description="Multi-agent AI untuk eksplorasi data Olist Brazilian E-commerce",
    version="1.0.0",
)
```

Inisialisasi FastAPI app dengan metadata. Metadata ini muncul di auto-generated docs (`/docs` dan `/redoc`).

```python
_rate_store: dict[str, list[float]] = defaultdict(list)
_rate_lock  = threading.Lock()
RATE_LIMIT  = 20
RATE_WINDOW = 60
```

State global untuk rate limiter. `defaultdict(list)` memastikan key yang belum ada otomatis diinisialisasi dengan list kosong — tidak perlu cek `if session_id not in _rate_store` sebelum append.

`_rate_lock` dan `_rate_store` dideklarasikan di module level (bukan di dalam function) agar shared across semua request yang masuk — kalau dideklarasikan di dalam function, setiap request punya instance sendiri dan rate limiting tidak akan bekerja.

---

## `check_rate_limit(session_id: str) -> bool`

**Purpose:** menentukan apakah request dari `session_id` tertentu masih dalam batas rate limit.

**Parameters:**
- `session_id: str` — UUID session yang sedang melakukan request

**Returns:** `True` kalau request boleh dilanjutkan, `False` kalau sudah melewati limit

**Edge cases:**
- Session baru (belum pernah request) → `defaultdict` otomatis buat list kosong → selalu return `True`
- Concurrent requests dari session yang sama → `threading.Lock()` memastikan hanya satu thread yang bisa modifikasi `_rate_store` pada satu waktu

### Internal Steps

**Step 1 — Tentukan window:**
```python
now = time.time()
window_start = now - RATE_WINDOW   # 60 detik yang lalu
```

**Step 2 — Acquire lock dan bersihkan timestamp expired:**
```python
with _rate_lock:
    _rate_store[session_id] = [
        t for t in _rate_store[session_id] if t > window_start
    ]
```

List comprehension ini membuang semua timestamp yang sudah lebih dari 60 detik lalu. Hanya timestamp dalam window aktif yang dipertahankan. Operasi ini dilakukan di dalam `with _rate_lock` agar read + write terjadi secara atomic.

**Step 3 — Cek limit dan update:**
```python
    if len(_rate_store[session_id]) >= RATE_LIMIT:
        return False

    _rate_store[session_id].append(now)
    return True
```

Kalau jumlah request dalam window sudah mencapai limit → return `False`. Kalau belum → append timestamp sekarang dan return `True`. Append dilakukan di dalam lock yang sama dengan check — ini yang membuat operasi atomic dan mencegah race condition.

---

## `ChatRequest` dan `ChatResponse`

Dua Pydantic model yang mendefinisikan schema request dan response untuk endpoint `/chat`.

```python
MAX_MESSAGE_LENGTH = 500

class ChatRequest(BaseModel):
    message: str
    session_id: str | None = None
```

### `validate_message(cls, v: str) -> str`

**Purpose:** validator untuk field `message` — strip whitespace, cek kosong, cek panjang.

**Parameters:** `v: str` — nilai field `message` sebelum divalidasi

**Returns:** `v` yang sudah di-strip kalau valid

**Edge cases:**
- Message berisi hanya spasi → setelah `v.strip()` jadi string kosong → raise `ValueError`
- Message tepat 500 karakter → valid, lolos
- Message 501 karakter → raise `ValueError`

```python
@field_validator("message")
@classmethod
def validate_message(cls, v: str) -> str:
    v = v.strip()
    if not v:
        raise ValueError("Message tidak boleh kosong")
    if len(v) > MAX_MESSAGE_LENGTH:
        raise ValueError(
            f"Message terlalu panjang. Maksimal {MAX_MESSAGE_LENGTH} karakter "
            f"(sekarang {len(v)} karakter)."
        )
    return v
```

### `validate_session_id(cls, v: str | None) -> str | None`

**Purpose:** memastikan `session_id` yang dikirim client adalah UUID v4 yang valid.

**Parameters:** `v: str | None` — nilai `session_id`, bisa `None` kalau tidak dikirim

**Returns:** `v` kalau valid UUID, `None` kalau tidak dikirim

**Edge cases:**
- `session_id` tidak dikirim (`None`) → return `None`, server akan generate UUID baru di handler
- `session_id` berupa string arbitrary seperti `"user1"` → `uuid.UUID("user1")` raise `ValueError` → Pydantic tangkap dan return 422

```python
@field_validator("session_id")
@classmethod
def validate_session_id(cls, v: str | None) -> str | None:
    if v is None:
        return v
    try:
        uuid.UUID(str(v))
    except ValueError:
        raise ValueError("session_id harus berformat UUID yang valid.")
    return v
```

---

## Exception Handlers

### `global_exception_handler(request, exc)`

**Purpose:** catch semua unhandled exception di level middleware — mencegah stack trace bocor ke client.

Bersifat catch-all: apapun yang tidak ditangani oleh handler lebih spesifik akan sampai ke sini. Error di-log ke server (`print`) tapi response ke client selalu generik.

### `http_exception_handler(request, exc)`

**Purpose:** override default FastAPI HTTPException handler untuk memastikan format response konsisten `{"detail": "..."}` di semua HTTP error.

Tanpa override ini, FastAPI punya format default-nya sendiri untuk HTTPException yang bisa berbeda dengan format error lainnya.

---

## `health_check() -> dict`

**Purpose:** konfirmasi API sedang berjalan. Trivial — langsung return status `"ok"`.

Berguna untuk monitoring dan sebagai pre-check sebelum test suite dijalankan.

---

## `chat(request: ChatRequest) -> ChatResponse`

**Purpose:** main handler untuk endpoint `POST /chat` — titik integrasi antara FastAPI layer dan Orchestrator layer.

**Parameters:**
- `request: ChatRequest` — sudah divalidasi Pydantic sebelum masuk handler

**Returns:** `ChatResponse` dengan `answer` dari agent dan `session_id` yang dipakai

**Edge cases:**
- `request.session_id` adalah `None` → generate UUID baru
- Rate limit terlampaui → raise `HTTPException(429)` sebelum memanggil `run()`
- `run()` raise exception → ditangkap `global_exception_handler`, return 500

### Internal Steps

**Step 1 — Resolve session ID:**
```python
session_id = request.session_id or str(uuid.uuid4())
```
Satu baris yang menangani dua kasus: kalau client kirim session_id → pakai itu. Kalau tidak → generate baru.

**Step 2 — Rate limit check:**
```python
if not check_rate_limit(session_id):
    raise HTTPException(
        status_code=429,
        detail=f"Terlalu banyak request. Maksimal {RATE_LIMIT} pesan per menit.",
    )
```
Rate limit diperiksa sebelum memanggil `run()` — tidak ada token OpenAI yang terpakai kalau request sudah di-limit di sini.

**Step 3 — Panggil Orchestrator:**
```python
answer = run(query=request.message, session_id=session_id)
```
Satu-satunya titik di mana `main.py` menyentuh logic agent. `main.py` tidak perlu tahu apa yang terjadi di dalam `run()` — hanya perlu tahu input dan output-nya.

**Step 4 — Return response:**
```python
return ChatResponse(answer=answer, session_id=session_id)
```

---

## `clear_session(session_id: str) -> dict`

**Purpose:** hapus conversation history untuk sesi tertentu. Dipanggil saat user klik "New Chat" di Streamlit.

**Parameters:**
- `session_id: str` — path parameter dari URL `/session/{session_id}`

**Returns:** `{"status": "deleted", "session_id": session_id}`

**Edge cases:**
- `session_id` bukan UUID valid → raise `HTTPException(400)` sebelum memanggil `delete_session()`
- `session_id` valid tapi tidak ada di memory → `delete_session()` tetap dipanggil, return 200 (by design — dari sisi client hasilnya sama)

```python
@app.delete("/session/{session_id}")
def clear_session(session_id: str):
    try:
        uuid.UUID(session_id)
    except ValueError:
        raise HTTPException(status_code=400, detail="session_id tidak valid.")

    delete_session(session_id)
    return {"status": "deleted", "session_id": session_id}
```

Validasi UUID di sini dilakukan manual (bukan via Pydantic) karena `session_id` adalah path parameter, bukan request body — Pydantic validator hanya aktif untuk request body model.

---

## Dependency Graph

```
main.py
  ├── FastAPI           (web framework)
  ├── Pydantic          (input validation)
  ├── threading         (rate limiter lock)
  ├── uuid              (UUID generation + validation)
  ├── collections       (defaultdict untuk rate store)
  └── agents.orchestrator
        ├── run()           ← dipanggil di chat()
        └── delete_session() ← dipanggil di clear_session()
```

`main.py` hanya import dua function dari `agents.orchestrator` — tidak ada coupling ke tools, prompts, atau clients secara langsung. Ini memastikan API layer tetap thin dan tidak tahu detail implementasi agent.
