# 08. Kesalahan Umum Pemula ⚠️

Main API itu sedikit beda dengan Web Biasa. Hati-hati di sini.

### 1. Status Code 200 untuk Error (Kebohongan Publik) 🤥
Pemula sering me-return status 200 (OK) padahal datanya tidak ketemu.
❌ **Salah**: `return response()->json(['error' => 'Not Found'], 200);`
✅ **Benar**: `return response()->json(['error' => 'Not Found'], 404);`
Gunakan HTTP Status Code yang benar:
- **200**: Sukses.
- **201**: Berhasil dibuat (Created).
- **400**: Input user salah (Bad Request).
- **404**: Data tidak ketemu (Not Found).
- **500**: Server meledak (Internal Error).

### 2. Header `Accept: application/json`
Saat ngetes di Postman, terkadang Laravel mengira kamu adalah Browser, jadi dia membalas dengan HTML kalau error.
**Solusi**: Di Postman, tab **Headers**, tambahkan:
- Key: `Accept`
- Value: `application/json`
Ini memberitahu Laravel: *"Hei, aku ini Robot, tolong balas pakai JSON, jangan HTML."*

### 3. Lupa `api.php`
Sudah nulis route di `web.php` tapi aksesnya `/api/produk`. Ya gak ketemu.
Ingat:
- `routes/web.php` -> Tanpa prefix.
- `routes/api.php` -> Otomatis ada prefix `/api`.

### 4. CSRF Token Error
Kalau kamu coba `POST` ke `web.php` tanpa token CSRF, pasti error 419 Page Expired.
Makanya untuk API, **WAJIB** pakai `routes/api.php` karena di sana fitur CSRF dimatikan.
