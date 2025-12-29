# 01. Cerita Masalah Nyata 😫

## Bencana "Database Beda Versi"

Dulu, programmer membuat database secara manual pakai **PHPMyAdmin** (Klik New Table -> Isi Kolom -> Save).
Cara ini terlihat mudah, tapi MENGERIKAN saat kerja tim.

### Skenario Horor:
1.  **Si Budi (di rumah)** menambahkan kolom `diskon` di tabel `products`.
2.  **Si Ani (di kantor)** coding fitur yang butuh kolom `diskon` itu.
3.  Ani menarik kode Budi (Git Pull), lalu menjalankannya.
4.  **ERROR!** `Column 'diskon' not found`.

Kenapa?
Karena Budi cuma kirim **KODE PHP**-nya.
Budi LUPA bilang ke Ani: *"Eh Ani, tolong buka PHPMyAdmin kamu, tambah kolom diskon manual ya."*

Bayangkan kalau ada 100 perubahan tabel?
Tim developernya bakal berantem tiap hari cuma gara-gara struktur databasenya beda-beda.

### Masalah Lain: Deploy ke Server ☁️
Saat aplikasinya mau ditaruh di Internet (Live Server).
Kamu harus ingat-ingat: *"Duh, tabel apa aja ya yang kemarin saya buat di lokal?"*
Kalau lupa satu tabel saja, aplikasi error total.

---

## Solusi: Database Migration 🚀

Laravel punya fitur bernama **MIGRATION**.
Migration adalah **File Kodingan** yang isinya instruksi membuat tabel.

Contoh isinya:
*"Hai Laravel, tolong buatkan tabel Produk, kolomnya Nama dan Harga."*

File ini ikut tersimpan di Git.
Jadi saat Budi nambah kolom, Ani tinggal jalankan satu perintah:
`php artisan migrate`

Boom! Database Ani otomatis punya kolom baru yang sama persis dengan Budi.
Tidak ada lagi drama "Lupa nambah kolom".
