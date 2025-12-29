# 06. Contoh Real Dunia Kerja: Deploy Laravel ke cPanel 🐘

Ini skill wajib Freelancer Indonesia. Client seringnya beli hosting cPanel murah.

### 1. Siapkan File
- Di laptop: Jalankan `composer install --optimize-autoloader --no-dev`.
- Compress folder project jadi `project.zip` (KECUALI `node_modules`).

### 2. Upload ke cPanel
- Buka File Manager.
- Upload `project.zip` ke folder di luar `public_html` (misal: buat folder `laravel_app`).
- Extract.

### 3. Pindahkan Public
- Isi folder `laravel_app/public` (index.php, .htaccess, robots.txt, dll) PINDAHKAN ke folder `public_html` (root domain).
- **Edit index.php**:
  Ubah baris:
  `require __DIR__.'/../vendor/autoload.php';`
  Menjadi (arahkan ke folder laravel_app tadi):
  `require __DIR__.'/../laravel_app/vendor/autoload.php';`
  (Lakukan juga buat `bootstrap/app.php`).

### 4. Database
- Buka "MySQL Databases" di cPanel. Buat DB baru & User baru.
- Buka "phpMyAdmin". Import file SQL dari laptopmu.
- Edit file `.env` di server: Masukkan nama DB, User, Pass hosting.

### 5. Storage Link
- Di cPanel Terminal (kalau ada) atau pakai Route sementara:
- Jalankan `php artisan storage:link` biar gambar produk muncul.

Ribet? Sedikit.
Tapi ini cara termurah ($1-2/bulan) dan paling umum.
