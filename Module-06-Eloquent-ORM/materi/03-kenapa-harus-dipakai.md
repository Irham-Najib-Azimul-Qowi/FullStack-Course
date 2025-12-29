# 03. Kenapa Harus Dipakai? 🌟

Selain masalah keamanan (SQL Injection) tadi, ada alasan lain kenapa Senior Dev cinta Eloquent.

### 1. Database Agnostic (Gak Pilih Kasih)
Hari ini bosmu pakai MySQL.
Besok bosmu ganti jadi PostgreSQL atau SQL Server.

Kalau kamu pakai SQL Manual, kamu MAMPUS.
Karena sintaks SQL MySQL beda dikit sama PostgreSQL. Kamu harus rewrite semua kodemu.

Kalau pakai Eloquent? **SANTAI.**
Kode `Product::all()` akan diterjemahkan oleh Laravel ke bahasa yang sesuai dengan database yang aktif.
Kamu nggak perlu ubah kodingan PHP-mu sama sekali.

### 2. Fitur "Magic" 🪄
Eloquent punya banyak sihir helper:
- `$product->created_at->diffForHumans()` -> Hasilnya: "2 hours ago".
- `$user->posts` -> Otomatis ambil semua postingan milik user itu (Relasi).

Hal-hal kecil ini yang bikin kerjaan selesai 2x lebih cepat.

### 3. Readable (Manusiawi)
Bandingkan:
- SQL: `SELECT * FROM products ORDER BY price DESC LIMIT 5`
- Eloquent: `Product::orderBy('price', 'desc')->take(5)->get()`

Kurang lebih sama panjangnya, tapi Eloquent terasa seperti membaca kalimat bahasa Inggris.
*"Product, order by price descending, take 5, get it."*
Enak kan?
