# 03. Kenapa Harus Dipakai? (Meninggalkan Masa Lalu) 🚪

Kenapa kita tidak pakai gaya lama saja? Toh sama-sama jalan?

### 1. `const` Mencegah Bug Konyol 🛡️
Dulu:
`var pajak = 0.1;`
Di baris 100 tidak sengaja ketulis:
`pajak = "Bebas Pajak";` (Tipe data berubah).
Aplikasi error saat perhitungan matematika.

Sekarang:
`const PAJAK = 0.1;`
Kalau kamu ubah `PAJAK = 0.5`, JavaScript langsung teriak error sebelum aplikasimu jalan.
Lebih aman!

### 2. `this` yang Lebih Masuk Akal (Arrow Function) 🎯
Di fungsi biasa (`function`), kata kunci `this` itu membingungkan (berubah-ubah tergantung siapa yang manggil).
Di Arrow Function `() =>`, `this` itu konsisten.
Ini SANGAT PENTING di React Class Component (walaupun sekarang kita pakai Functional Component, tapi konsepnya tetap penting).

### 3. Lebih Pendek & Bersih 🧹
Kode pendek = Lebih sedikit bug = Developer bahagia.
```javascript
// Lama
orang.map(function(o) { return o.nama; });

// Baru
orang.map(o => o.nama);
```
Beda jauh kan?

### 4. Standar Industri
Kalau kamu melamar kerja dan masih coding pakai `var`, pewawancara akan berpikir:
*"Anak ini belajar dari tutorial tahun 2010 ya?"*
Pakailah ES6 biar terlihat profesional.
