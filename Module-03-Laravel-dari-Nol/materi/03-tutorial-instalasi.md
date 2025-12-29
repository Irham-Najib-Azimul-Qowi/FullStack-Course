# 03. Tutorial Instalasi (Wajib Berhasil) 💻

Ini adalah tahap di mana banyak pemula gugur.
Ikuti pelan-pelan. Jangan panik kalau merah (error). Baca errornya.

### Langkah 1: Cek PHP
Pastikan XAMPP sudah nyala (Apache & MySQL).
Buka terminal (CMD/PowerShell), ketik:
`php -v`
Harus muncul versi PHP (Minimal 8.0 ke atas untuk Laravel modern).

### Langkah 2: Install Composer
1.  Download **Composer-Setup.exe** dari `getcomposer.org`.
2.  Install (Next, Next, Next saja).
3.  Tutup terminal lama, buka terminal baru.
4.  Ketik: `composer -v`
5.  Kalau muncul logo Composer besar, berarti sukses! 🎉

### Langkah 3: Install Laravel Installer
Kita install alat pemasang Laravel biar gampang.
Ketik di terminal:
`composer global require laravel/installer`

### Langkah 4: Membuat Project Nexa Store
Masuk ke folder htdocs (atau folder kerja kamu):
`cd C:\xampp\htdocs`

Lalu perintahkan Composer membuat project:
`composer create-project laravel/laravel nexa-store`

Tunggu. Ini butuh internet. Composer sedang mendownload "Rumah Siap Rakit" tadi.
Bisa 5-10 menit tergantung internetmu.

### Langkah 5: Menyalakan Server
Masuk ke foldernya:
`cd nexa-store`

Nyalakan server Laravel:
`php artisan serve`

Akan muncul tulisan:
`Server running on [http://127.0.0.1:8000]`

Buka browser, ketik alamat itu.
Apakah muncul logo Laravel besar?
**SELAMAT! Kamu resmi jadi Laravel Developer.** 🚀
