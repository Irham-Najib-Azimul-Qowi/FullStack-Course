# 00. Gambaran Besar: Satpam Digital (Authentication) 👮‍♂️

## Jangan Biarkan Pintu Terbuka!

Di Modul 7, kita berhasil membuat API.
Tapi ada satu masalah fatal: **Siapapun bisa mengaksesnya.**
Bayangkan kalau endpoint `/api/products` (DELETE) bisa diakses oleh orang iseng. Habis semua dagangan kita.

Di Modul 8 ini, kita akan menyewa **Satpam**.
Nama satpamnya adalah **LARAVEL SANCTUM**.

### 🎯 Tujuan Modul Ini
Setelah modul ini, kamu akan:
1.  Paham bedanya Login Website (Session) vs Login API (Token).
2.  Bisa membuat fitur **Register & Login** via API.
3.  Bisa memproteksi Route supaya cuma bisa diakses oleh user yang sudah login.

### 🧩 Apa yang Akan Kita Pelajari?
- **01. Masalah Nyata**: Bahaya API telanjang.
- **02. Apa Itu Token**: Tiket masuk ke wahana permainan.
- **03. Setup Sanctum**: Menginstall sistem keamanan.
- **04. Login Flow**: Tukar Password dengan Token.
- **05. Protected Routes**: Area khusus VIP.

Ini adalah modul terpenting untuk keamanan. Jangan sampai terlewat!
