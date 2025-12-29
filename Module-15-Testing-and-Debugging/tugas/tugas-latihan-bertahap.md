# Tugas Latihan: The Tester 🧪

Kamu akan menjadi Quality Assurance (QA) Engineer sehari.

---

## Misi 1: Install Pest (Jika belum) 🛠️
Laravel terbaru sudah bawaan Pest.
Cek dengan `php artisan test`.
Kalau tampilannya cantik modern, berarti sudah Pest.
Kalau tampilannya kaku (PHPUnit style), install plugin Pest:
`composer require pestphp/pest --dev --with-all-dependencies`
`php artisan pest:install`

## Misi 2: Login Test Suite 🔐
Buat file `tests/Feature/AuthTest.php`.
Skenario yang harus dites:
1.  User bisa login dengan benar.
2.  User tidak bisa login password salah.
3.  User tidak bisa login email yang tidak terdaftar.

## Misi 3: Product Test Suite 📦
Buat file `tests/Feature/ProductTest.php`.
Skenario:
1.  Halaman `/api/products` bisa dibuka (Status 200).
2.  Guest tidak bisa POST ke `/api/products` (Status 401).

---

## checklist Keberhasilan ✅
- [ ] Terminal berwarna HIJAU semua (PASS).
- [ ] Tidak ada tes yang MERAH (FAIL).
- [ ] Saya merasa aman kalau mau utak-atik kode, karena ada robot yang jagain.

Ingat: **Red, Green, Refactor**.
1.  Buat tes (Merah/Gagal karena fitur belum ada).
2.  Buat fitur (Hijau/Berhasil).
3.  Rapikan kode (Refactor).
Itulah siklus hidup programmer pro.
