# 00. Gambaran Besar: Membuka Pintu Belakang (API) 🚪

## Selamat Datang di "Headless Architecture"

Di Modul 1-6, kita membuat website "Tradisional".
Laravel masak data di dapur (Controller), lalu menghiasnya di piring (View/Blade), baru disajikan ke tamu (Browser).

Tapi... **Bagaimana kalau tamunya bukan Browser?**
Bagaimana kalau tamunya adalah Aplikasi Android? Atau iPhone? Atau jam tangan pintar?
Mereka TIDAK MEMBUTUHKAN piring hiasan kita (HTML/CSS). Mereka cuma butuh makanannya (Data Mentah).

Di Modul 7 ini, kita akan belajar membuat **REST API**.
Kita akan membuang View (Blade), dan menggantinya dengan **JSON**.
Kita mengubah Laravel dari "Restoran Dine-In" menjadi "Dapur Delivery Online".

### 🎯 Tujuan Modul Ini
Setelah modul ini, kamu akan:
1.  Paham kenapa dunia modern meninggalkan Monolith (Blade) dan pindah ke API.
2.  Bisa membaca dan menulis **JSON** (Bahasa universal internet).
3.  Menggunakan **Postman / Thunder Client** untuk ngetes API (karena kita gak bisa tes di browser biasa lagi).

### 🧩 Apa yang Akan Kita Pelajari?
- **01. Masalah Nyata**: Kenapa Aplikasi HP tidak bisa baca HTML.
- **02. Apa Itu REST API**: Standar komunikasi antar mesin.
- **03. JSON**: Format data yang wajib dikuasai.
- **04. HTTP Methods**: GET, POST, PUT, DELETE (Level lanjut).
- **05. Standard Response**: Cara membuat balasan API yang profesional.

Siapkan tool barumu. Kita tidak akan sering buka Chrome lagi. Kita akan pakai **Postman**.
