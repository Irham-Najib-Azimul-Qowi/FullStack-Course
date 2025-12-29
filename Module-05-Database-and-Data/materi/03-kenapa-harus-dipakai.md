# 03. Kenapa Harus Dipakai? (Data Integrity) 🛡️

Selain masalah "Kerja Tim" tadi, Database & Migration menjaga **INTEGRITAS DATA**.

### 1. Data Type Guard (Satpam Tipe Data)
Kalau kamu simpan data di Excel/Variable, kamu bisa iseng nulis "Dua Ribu" di kolom Harga.
Di Database, itu **DITOLAK**.
Kolom `integer` hanya menerima angka murni.
Ini mencegah error saat perhitungan matematika nanti.

### 2. Primary Key (Identitas Unik) 🔑
Setiap baris data wajib punya **ID**.
Database menjamin TIDAK ADA dua user yang punya ID sama.
Laravel Migration otomatis membuatkan kolom `id` yang Auto-Increment (1, 2, 3, dst).
Jadi kita tidak perlu pusing mikirin nomor urut.

### 3. Timestamps (Jejak Waktu) ⏱️
Kapan produk ini dibuat? Kapan terakhir diedit?
Migration Laravel otomatis membuatkan kolom `created_at` dan `updated_at`.
Sistem ini mencatat waktu detik demi detik secara otomatis.
Berguna banget buat Audit (Siapa yang mengubah data ini dan kapan?).

---

## Jadi, Kita Pakai Database Apa?
Di course ini kita pakai **MySQL / MariaDB** (bawaan XAMPP).
Kenapa?
- Gratis.
- Paling populer di dunia kerja.
- Sangat kuat untuk menampung jutaan transaksi Nexa Store.

Tapi kerennya Laravel:
Kalau besok bosmu minta ganti ke **PostgreSQL** atau **SQLite**, kamu TIDAK PERLU ubah kodingan Migrationmu.
Cukup ganti settingan 1 baris di `.env`. Migrationnya jalan dimanapun. Sakti!
