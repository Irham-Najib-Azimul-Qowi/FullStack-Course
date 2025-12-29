# 07. Kaitan dengan Project: Struktur MVC Nexa Store 🏬

Mulai hari ini, kita akan menerapkan disiplin MVC di project `nexa-store` kita.

### Misi Hari Ini: "Structuring"
Kita akan membuat Controller kosong untuk fitur-fitur masa depan.
Jalankan perintah ini di terminal projectmu:

1.  `php artisan make:controller ProductController`
    - Nanti untuk mengatur barang dagangan.
2.  `php artisan make:controller TransactionController`
    - Nanti untuk mengatur pembelian.
3.  `php artisan make:controller UserController`
    - Nanti untuk mengatur profil member.

### Cek Hasilnya
Lihat di `app/Http/Controllers`.
Harusnya sudah ada 3 file baru itu.

### Persiapan View
Buat folder-folder ini di `resources/views`:
- `/products` (Nanti isi: `index.blade.php`, `show.blade.php`)
- `/transactions`
- `/users`

Sekarang "Rak-rak" lemari kita sudah siap.
Di modul-modul berikutnya, kita tinggal mengisi rak-rak ini dengan baju (Kode).
Struktur yang rapi di awal = 50% kesuksesan proyek.
