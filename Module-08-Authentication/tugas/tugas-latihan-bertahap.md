# Tugas Latihan: Menjadi Satpam Digital 👮‍♂️

Di modul ini, kita akan main roleplay sebagai Hacker dan Satpam.
Tujuannya: Memastikan API Nexa Store aman dari serangan luar.

---

## Misi 1: Setup Admin User (Seeder)
Kita butuh akun untuk login.
1.  Buat `UserSeeder`: `php artisan make:seeder UserSeeder`.
2.  Isi codingan untuk buat user:
    ```php
    User::create([
        'name' => 'Admin Nexa',
        'email' => 'admin@nexastore.com',
        'password' => Hash::make('rahasia123')
    ]);
    ```
3.  Jalankan: `php artisan db:seed --class=UserSeeder`.

## Misi 2: Build AuthController 🏗️
1.  Buat `AuthController` di folder `Api`.
2.  Bikin method `login`.
    - Validasi: email required.
    - Cek password pakai `Hash::check`.
    - Return token Sanctum.
3.  Bikin method `logout`.
    - Hapus token via `$request->user()->currentAccessToken()->delete()`.

## Misi 3: Proteksi Route Product 🛡️
1.  Di `routes/api.php`:
    - Biarkan `GET /products` (Public).
    - Bungkus `POST`, `PUT`, `DELETE` dalam group middleware `auth:sanctum`.

## Misi 4: Uji Coba (Postman Challenge) 🧪
1.  **Coba Hack**: Request DELETE `/api/products/1` **TANPA TOKEN**.
    - Harapan: Error 401 Unauthorized (Gagal).
2.  **Login Resmi**: Request POST `/api/login` (email: `admin@nexastore.com`, pass: `rahasia123`).
    - Harapan: Dapat Token String `1|AbCde...`.
3.  **Akses Resmi**: Request DELETE `/api/products/1` **DENGAN TOKEN** (Bearer Token).
    - Harapan: Sukses (Produk terhapus).
4.  **Logout**: Request POST `/api/logout` dengan token.
    - Harapan: Sukses. Token tadi gak bisa dipakai lagi.

---

## Checklist Keberhasilan ✅
- [ ] Saya bisa membedakan Route Public vs Route Protected.
- [ ] Saya bisa mendapatkan Token lewat login.
- [ ] Saya bisa menggunakan Token di Header Authorization.
- [ ] Token saya tidak berguna lagi setelah Logout.

Jika semua aman, berarti Backend Nexa Store kamu sudah **PRODUCTION READY** (secara keamanan dasar).
Saatnya kita pindah ke dunia Frontend yang penuh warna! 🌈
