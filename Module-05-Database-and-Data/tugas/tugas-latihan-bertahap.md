# Tugas Latihan: Membangun Fondasi Database Nexa Store 👷‍♂️

Di modul ini, kita akan bekerja FULL di Terminal dan PHPMyAdmin.
Pastikan XAMPP (Apache & MySQL) sudah hijau.

---

## Misi 1: Setup Koneksi Database 🔌
1.  Buka PHPMyAdmin di browser.
2.  Buat database kosong baru dengan nama `latihan_laravel`.
3.  Buka project `latihan-laravel` (bekas modul 3).
4.  Edit file `.env`: `DB_DATABASE=latihan_laravel`.
5.  Restart server (`Ctrl+C` -> `php artisan serve`).

## Misi 2: Membuat Tabel Biodata 📇
Kita butuh tabel untuk menyimpan data siswa.
1.  Buat Migration: `php artisan make:migration create_students_table`.
2.  Desain kolomnya:
    - `name` (String)
    - `email` (String, harus Unique)
    - `birth_date` (Date)
    - `pocket_money` (Integer)
3.  Jalankan Migrate: `php artisan migrate`.
4.  **Bukti Lulus**: Tabel `students` muncul di PHPMyAdmin.

## Misi 3: Nexa Store Database (The Real Deal) 🏬
Sekarang pindah ke project `nexa-store`.

1.  Setup database `db_nexa_store` di `.env`.
2.  Buat Migration `create_products_table`:
    - `name` (String)
    - `price` (Decimal)
    - `stock` (Integer)
    - `description` (Text)
3.  Buat Migration `create_transactions_table` (Tantangan):
    - `transaction_code` (String)
    - `grand_total` (Integer)
    - `customer_name` (String)
    - `status` (String, default: 'PENDING')
4.  Jalankan Migrate.

## FAQ (Kalau Error)
- **Q**: "Access denied for user 'root'@'localhost'?"
  **A**: Cek password di `.env`. Kalau XAMPP default, `DB_PASSWORD` harusnya kosong.
- **Q**: "Unknown database?"
  **A**: Kamu belum buat database-nya di PHPMyAdmin. Laravel tidak bisa buat database sendiri, dia cuma bisa buat tabel.

Selamat! Fondasi datamu sudah siap.
Di Modul 6, kita akan belajar cara **MENGISI** dan **MENGAMBIL** data dari tabel-tabel ini pakai Eloquent.
