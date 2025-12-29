# 08. Kesalahan Umum Pemula ⚠️

### 1. `APP_DEBUG=true` di Production ☠️
Ini dosa besar.
Kalau error, user bisa lihat "Environment variables", password DB, key API, dll.
Selalu set `false` di server.

### 2. Mixed Content (HTTP vs HTTPS) 🔒
Frontendmu di Vercel otomatis HTTPS (Gembok Hijau).
Tapi Backendmu di hosting murah masih HTTP (Gembok Merah).
Browser akan nge-blok request API: *"This request has been blocked; the content must be served over HTTPS."*
**Solusi**: Pastikan Backend juga pakai HTTPS (SSL Gratis cPanel / LetsEncrypt).

### 3. Lupa `storage:link` 🖼️
Upload gambar berhasil, tapi di website gambarnya broken (404).
Biasanya karena folder `public/storage` belum di-symlink ke `storage/app/public`.
Perintah `php artisan storage:link` wajib dijalankan di server.

### 4. `.env` Ikut ke-Upload ke GitHub 😱
Jangan pernah commit file `.env` ke GitHub (apalagi public repo).
Password servermu bisa discan bot hacker dalam 3 detik.
Pastikan `.env` ada di dalam file `.gitignore`.
