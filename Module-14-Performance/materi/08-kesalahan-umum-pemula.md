# 08. Kesalahan Umum Pemula ⚠️

### 1. Premature Optimization (Terlalu Rajin)
Belum apa-apa sudah mikirin Cache, Redis, Load Balancer.
Padahal usernya cuma 1 (diri sendiri).
**Aturan**: Fokus dulu kode yang Benar dan Bersih (Eager Loading & Pagination). Jangan optimasi yang aneh-aneh sebelum terbukti lemot.

### 2. Lupa Index Database 📇
Kalau kamu sering cari data pakai `where('email', '...')`.
Pastikan kolom `email` punya **INDEX** di database.
Tanpa Index, database melakukan *Full Table Scan* (baca semua baris satu-satu). Lambat!
Migration: `$table->string('email')->index();`

### 3. Mengambil Kolom Sampah `select(*)`
Kalau tabel User punya kolom `bio` yang panjang banget (Text), tapi kamu cuma butuh `name`.
Jangan `User::all()`.
Pakai `User::select('id', 'name')->get()`.
Hemat bandwidth.

### 4. Menghitung Jumlah Data pakai `.get()->count()`
Salah: `Product::where('active', 1)->get()->count()`
Ini mengambil SEMUA data ke PHP, baru dihitung. BOROS MEMORI.
Benar: `Product::where('active', 1)->count()`
Ini cuma kirim query `SELECT COUNT(*)` ke database. PHP cuma terima 1 angka. Jauh lebih ringan.
