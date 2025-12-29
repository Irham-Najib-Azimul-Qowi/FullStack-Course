# 07. Kaitan dengan Project: Membangun Gudang Nexa Store 🏗️

Saatnya kita kotori tangan kita di project `nexa-store`.

### Misi Hari Ini: "Database Initialization"

Kita akan menyiapkan database MySQL asli untuk nexa store.

1.  **Buat Database Kosong**
    - Buka PHPMyAdmin.
    - Buat database baru: `db_nexa_store`.

2.  **Koneksikan Laravel**
    - Buka file `.env` di projectmu.
    - Cari baris `DB_DATABASE`.
    - Ubah jadi: `DB_DATABASE=db_nexa_store`.
    - (Pastikan username `root` dan password kosong, sesuai default XAMPP).

3.  **Buat Migration Produk**
    - `php artisan make:migration create_products_table`.
    - Copy paste kode skema dari Materi 06 tadi.

4.  **Luncurkan**
    - `php artisan migrate`.

### Cek Hasil
Sekarang project Laravelmu sudah tersambung ke Database sungguhan.
Kalau kamu restart laptop, tabel `products` itu akan tetap ada.
Kita sudah siap menampung ribuan barang!
