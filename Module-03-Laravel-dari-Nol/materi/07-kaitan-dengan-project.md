# 07. Kaitan dengan Project: NEXA STORE 🏬

Hari ini adalah hari bersejarah.
Hari ini **Nexa Store Lahir**.

### Apa yang kita lakukan sekarang?
Kita tidak akan ngoding fitur belanja dulu.
Kita akan **INSTALASI & SETUP ENVIRONMENT**.

### Checklist Setup Nexa Store
1.  **Create Project**: `composer create-project laravel/laravel nexa-store`
2.  **Git Init**: `git init` (Supaya ada backup sejarah kodingan).
3.  **Run Server**: `php artisan serve`.

Di tahap ini, Nexa Store masih berupa halaman kosong bawaan Laravel.
Tapi fondasinya sudah berdiri.
Ibarat ruko, kita sudah sewa rukonya, kuncinya sudah di tangan.
Besok (Modul 4), kita akan mulai sekat-sekat ruangannya (MVC).

### Struktur Folder Nexa Store Nanti
Nanti kita akan sering main di sini:
- `app/Models/Product.php` (Representasi Barang)
- `app/Http/Controllers/ProductController.php` (Logika Jualan)
- `resources/views/products/index.blade.php` (Tampilan Katalog)

Jangan hapus folder apapun yang belum kamu paham fungsinya. Biarkan default dulu.
