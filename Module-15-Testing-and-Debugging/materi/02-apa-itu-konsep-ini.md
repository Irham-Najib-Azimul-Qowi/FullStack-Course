# 02. Apa Itu Testing & Debugging? 🕵️

### 1. Testing (Ujian)
Ada 2 jenis utama di Laravel:
- **Unit Testing**: Ngetes satu fungsi kecil. (Misal: Fungsi hitung diskon).
- **Feature Testing**: Ngetes satu fitur utuh. (Misal: User buka halaman, isi form, klik tombol, data masuk database).

Alatnya: **PHPUnit** (Standar) atau **Pest** (Modern & Simpel, favorit Laravel developer zaman now).

### 2. Debugging (Bedah Masalah)
Proses mencari kutu (Bug) saat aplikasi error.
- **Level Pemula**: `dd($data)` (Dump and Die). Muncul di layar, aplikasi mati. Bagus tapi kasar.
- **Level Pro**: `Log::info($data)`. Masuk ke file `storage/logs/laravel.log`. Aplikasi tetap jalan.
- **Level Sultan**: **Laravel Telescope**. Dashboard cantik buat liat semua query, error, dan request yang terjadi.

Kita akan fokus pakai **Pest** untuk testing karena sintaksnya sangat mirip bahasa manusia.
