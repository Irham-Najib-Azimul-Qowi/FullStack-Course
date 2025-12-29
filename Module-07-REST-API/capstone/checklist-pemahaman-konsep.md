# Capstone Modul 7: Nexa Store Goes Mobile Ready 📱

## Checklist Pemahaman Konsep 📋

- [ ] **JSON**: Saya paham JSON adalah bahasa universal (bukan cuma buat JS).
- [ ] **Method**: Saya paham bedanya GET (Ambil) dan POST (Kirim).
- [ ] **Endpoint**: Saya paham bedanya `/web` (untuk browser) dan `/api` (untuk mesin).
- [ ] **Response Codes**: Saya tahu 200 itu OK, 201 itu Created, 404 itu Not Found.

## Progress Project Nexa Store
Project `nexa-store` kamu sekarang punya dua wajah:
1.  **Wajah Web**: `ProductController.php` (Lama) -> Mengembalikan View HTML.
2.  **Wajah API**: `Api/ProductController.php` (Baru) -> Mengembalikan JSON.

Saat nanti kita belajar React (Modul 10), kita akan **MENGABAIKAN** wajah Web.
React akan ngobrol langsung sama Wajah API.
Jadi, pastikan API Controller kamu berjalan lancar tanpa error.

## Next Level: Authentication (Siapa Kamu?) 🔐
Sekarang API kita telanjang. Siapapun bisa POST barang.
Bahaya kan?
Di Modul 8, kita akan memasang Satpam (Authentication).
Kita akan pakai **Laravel Sanctum**.
Nanti, cuma orang yang punya **TOKEN** yang boleh akses API kita.

Siapkan mental. Security is serious business! 👮‍♂️
