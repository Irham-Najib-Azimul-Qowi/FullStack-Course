# Capstone Modul 5: Fondasi Data Nexa Store

## Checklist Pemahaman Konsep 📋

- [ ] **Database vs Table**: Saya paham Database itu gedung arsipnya, Table itu lemari-lemarinya.
- [ ] **Migration**: Saya paham Migration adalah cara kita mendesain lemari itu lewat kode PHP.
- [ ] **Data Types**: Saya paham bedanya `string` (teks pendek), `text` (teks panjang), dan `integer` (angka).
- [ ] **Env**: Saya paham bahwa settingan koneksi ada di file `.env`.

## Progress Project Nexa Store
Di tahap ini, database `db_nexa_store` harusnya sudah memiliki tabel-tabel berikut:
1.  `users` (Bawaan Laravel).
2.  `password_resets` (Bawaan Laravel).
3.  `personal_access_tokens` (Bawaan Laravel).
4.  `products` (Buatan kamu).
5.  `migrations` (Tabel sistem Laravel untuk mencatat riwayat).

## Next Level: ELOQUENT ORM 🪄
Sekarang kita punya gudang kosong.
Di Modul 6, kita akan mempekerjakan robot canggih bernama **ELOQUENT**.
Robot ini yang akan bertugas:
- Memasukkan barang ke gudang (Insert).
- Mengambil barang dari gudang (Select).
- Mengupdate stok (Update).
- Membuang barang rusak (Delete).

Tanpa SQL manual (`SELECT * FROM...`). Cukup perintah manusiawi.
Siap kenalan dengan Eloquent? Lanjut ke Modul 6!
