# 07. Kaitan dengan Project: NEXA STORE 🏬

Di project **Nexa Store**, kita akan menerapkan konsep Client-Server ini secara nyata.

### Struktur Project Kita Nanti

Kita akan membagi kode kita menjadi 2 folder besar:

1.  **`/backend-api` (Laravel)**
    - Ini adalah DAPUR kita.
    - Isinya kode PHP untuk mengatur Database Produk, User, dan Transaksi.
    - Di sini tidak ada HTML/CSS sama sekali. Murni logika & data (JSON).

2.  **`/frontend-app` (React/JS)**
    - Ini adalah BUKU MENU & MEJA kita.
    - Isinya kode JavaScript untuk menampilkan daftar produk yang cantik.
    - Dia akan "menelepon" backend untuk minta data.

### Skenario di Nexa Store

Nanti di Modul 12 (Integrasi), kita akan bikin fitur:
**"Admin Menambah Produk Baru"**

1.  Kamu akan bikin Form Input di React (Nama Produk, Harga, Stok).
2.  Saat admin klik "Simpan", React akan kirim **POST REQUEST** ke Laravel.
3.  Laravel menerima, validasi (harganya harus angka), lalu simpan ke Database MySQL.
4.  Laravel balas "Sukses".
5.  React memunculkan popup "Produk Berhasil Disimpan".

Kita pisahkan Frontend dan Backend supaya Nexa Store nanti bisa punya **Aplikasi Android** juga di masa depan, tanpa perlu mengubah Backend-nya. Backend-nya tetap satu, Client-nya bisa banyak (Web, Android, iOS).
