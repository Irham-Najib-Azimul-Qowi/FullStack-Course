# 02. Apa Itu Eager Loading? 📦

### 1. Lazy Loading (Pemalas)
Ini perilaku default Eloquent.
Dia baru mengambil data relasi **SAAT DIPANGGIL**.
- *"Ambil Transaksi dulu."* (Jalan kekantin).
- *"Eh butuh User-nya."* (Balik lagi ke kantin).
- *"Eh butuh Produk-nya."* (Balik lagi ke kantin).
Boros tenaga.

### 2. Eager Loading (Gercep/Semangat)
Ini teknik mengambil data relasi **DI AWAL**.
- *"Saya mau ke kantin, ada titipan gak?"*
- *"Nitip User sama Produk ya."*
- Jalan sekali, balik bawa semuanya.

Di Laravel, kuncinya ada di method `with()`.

---

### Pagination (Halaman) 📖
Kalau kamu punya 1 juta produk, JANGAN PERNAH pakai `Product::all()`.
RAM server akan penuh memuat 1 juta objek, lalu server **Crash (Out of Memory)**.
Browser user juga akan hang karena merender 1 juta baris HTML.

Solusi: **Pagination**.
Ambil 10 dulu. Kalau mau lihat sisanya, klik "Halaman 2".
Di Laravel, tinggal ganti `.get()` jadi `.paginate(10)`. Magic! 🪄
