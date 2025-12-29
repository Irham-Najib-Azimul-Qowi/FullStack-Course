# 08. Kesalahan Umum Pemula ⚠️

Database adalah komponen yang paling sensitif. Salah dikit, aplikasi mati total (Error 500).

### 1. `SQLSTATE[HY000] [1049] Unknown database` 🔥
**Artinya**: Laravel nyari database, tapi gak ketemu.
**Penyebab**: Kamu lupa bikin database di PHPMyAdmin. Atau salah ketik nama database di `.env`.
**Solusi**: Cek nama di `.env` vs PHPMyAdmin. Harus sama persis.

### 2. `Connection refused` 🔌
**Artinya**: Laravel gak bisa nelpon MySQL.
**Penyebab**: XAMPP MySQL modar (belum distart).
**Solusi**: Buka XAMPP Control Panel, klik Start di MySQL.

### 3. Lupa Save `.env` 💾
Kamu sudah ganti nama db, tapi kok error terus?
Ternyata file `.env` belum disave. Atau kamu perlu restart server (`Ctrl+C` lalu `php artisan serve` lagi).
Ingat: **Setiap ubah .env, WAJIB restart server.**

### 4. Typo Tipe Data (`sting` bukan `string`) ✍️
`$table->sting('name');` -> Error!
Laravel tidak akan memaafkan typo ini.
Baca pesan errornya perlahan. Dia akan memberitahu baris ke berapa yang salah.

### 5. Tabel Sudah Ada (Table 'products' already exists)
Kamu jalankan `php artisan migrate` dua kali.
MySQL marah: *"Woiy, tabelnya udah ada, ngapain dibuat lagi?"*
Solusi: Kalau mau ulang dari nol, pakai `php artisan migrate:fresh` (Hapus semua, buat ulang). **Hati-hati pakai ini kalau data sudah banyak!**
