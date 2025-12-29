# 05. Contoh Sederhana: Debugbar & Optimization 🕵️

Gimana cara kita tahu kalau ada N+1 Problem?
Kita butuh alat bantu: **Laravel Debugbar**.

### 1. Install Debugbar
`composer require barryvdh/laravel-debugbar --dev`
(Otomatis aktif kalau `APP_DEBUG=true`).

### 2. Cek Masalah
Buka halaman `/api/products` di browser/postman (Debugbar biasanya menyisipkan info di response JSON atau ada UI di bawah kalau view HTML).
Lihat bagian **Queries**.
Kalau angkanya puluhan/ratusan dan bentuknya mirip-mirip (`select * from users where id = ?`), berarti kamu kena N+1.

### 3. Fix It
Buka Controller:
```php
// SEBELUM (Misal 51 Query untuk 50 produk)
$products = Product::all();

// SESUDAH (Cuma 2 Query konstan)
$products = Product::with('category')->get();
```

Refresh halaman. Lihat Query count turun drastis.
Puas banget rasanya!
