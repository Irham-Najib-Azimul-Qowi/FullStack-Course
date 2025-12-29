# Tugas Latihan: Menerapkan MVC di Project Nexa Store 🛠️

Saatnya praktek nyata.
Buka VS Code, masuk ke project `nexa-store` yang sudah kamu install di Modul 3.

---

## Misi 1: Membuat Controller Produk 🍎
Kita akan membuat halaman yang menampilkan daftar produk.

1.  **Generate Controller**:
    Buka terminal, ketik: `php artisan make:controller ProductController`
2.  **Edit Controller** (`app/Http/Controllers/ProductController.php`):
    - Buat function `index`.
    - Buat array `$products` berisi 3 nama barang (bebas).
    - Return `view('products.index', ['list' => $products])`.
3.  **Setup View**:
    - Buat file `resources/views/products/index.blade.php`.
    - Pakai `@foreach` untuk menampilkan daftar barang tadi.
4.  **Register Route**:
    - Buka `routes/web.php`.
    - Tambahkan: `Route::get('/products', [ProductController::class, 'index']);`
    - Jangan lupa `use App\Http\Controllers\ProductController;` di atasnya.
5.  **Test**:
    - Buka `localhost:8000/products`.
    - Apakah daftar barangmu muncul?

---

## Misi 2: Halaman "Tentang Kami" (Simple Static) ℹ️
Kita butuh halaman statis untuk info toko.

1.  Buat `PageController`.
2.  Buat function `about`.
3.  Buat View `about.blade.php` yang berisi:
    - Judul "Nexa Store".
    - Paragraf deskripsi "Toko serba ada...".
4.  Pasang di Route `/about`.

---

## Misi 3: Passing Data Dinamis 🚀
Di halaman `/about` tadi, tambahkan data dinamis dari Controller:
- `$author = "Namamu";`
- `$year = 2024;`

Kirim ke View, lalu tampilkan di footer:
*"Created by [Namamu], Copyright [2024]"*

---

## 🔍 Checklist Keberhasilan
- [ ] Bisa buka `/products` tanpa error.
- [ ] Bisa buka `/about` tanpa error.
- [ ] Kodingan Logic ada di Controller, bukan di Route atau View.

Kalau sudah berhasil, selamat!
Kamu sudah resmi menggunakan pola arsitektur standar Facebook & Google (MVC).
Modul 5 kita akan ganti Dummy Array tadi dengan **DATABASE ASLI**. 🗄️
