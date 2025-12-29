# Capstone Modul 6: Nexa Store Dynamic 🏬

## Checklist Pemahaman Konsep 📋

- [ ] **Model = Tabel**: Saya paham bahwa `Product` adalah wakil dari tabel `products`.
- [ ] **Data Object**: Saya paham bahwa saat saya panggil `Product::find(1)`, saya dapat Object PHP, bukan Array biasa.
- [ ] **Fillable**: Saya paham gunanya `$fillable` untuk keamanan.
- [ ] **Collection**: Saya paham bahwa hasil `Product::all()` adalah Collection (Array yang super canggih).

## Progress Project Nexa Store
Sekarang, Nexa Store kamu bukan lagi "Website Kosong".
Dia sudah punya:
1.  **Database**: `db_nexa_store`.
2.  **Tabel**: `products`.
3.  **Model**: `Product.php`.
4.  **Controller**: `ProductController.php` yang terhubung ke DB.
5.  **View**: `products/index.blade.php` yang menampilkan data dinamis.

## Next Level: REST API 🤖
Sekarang website kita sudah bagus.
Tapi bos bilang: *"Kita mau bikin aplikasi Android juga."*
Aplikasi Android tidak butuh **View (HTML)**. Dia butuhnya **DATA MENTAH (JSON)**.

Di Modul 7, kita akan belajar cara mengubah Laravel menjadi **API Server**.
Kita akan membuang View, dan menggantinya dengan JSON Response.
Backend Engineer sejati hidup di dunia API. Siap? 🚀
