# 07. Kaitan dengan Project: NEXA STORE 🏬

Di Modul 2 ini, kita belum menyentuh database. Kodingan kita masih hardcode (ditulis manual).
Tapi logika yang kita pelajari hari ini akan menjadi **JANTUNG** dari fitur Nexa Store.

### Fitur yang Akan Memakai Logika Ini

1.  **Stok Alert (If-Else)**
    Di Dashboard Admin, kita akan warnai stok.
    ```php
    if ($stok < 5) {
        echo "WARNA MERAH (Barang mau habis!)";
    }
    ```

2.  **Role Management (Boolean + If)**
    Saat user login, kita cek:
    ```php
    if ($user->isAdmin) {
        showAdminMenu();
    } else {
        hideAdminMenu();
    }
    ```

3.  **Daftar Produk (Looping + Array)**
    Di halaman depan, kita akan menampilkan 50 produk.
    Kita tidak ngetik HTML 50 kali.
    Kita pakai `foreach($products as $p)` untuk mencetak kartu produk secara otomatis.

### Pesan Penting
Jangan remehkan logika `if` dan `foreach`.
90% bug di aplikasi besar terjadi karena programmer **salah logika If** atau **salah urutan Loop**.
Kuasai dasar ini, maka Framework Laravel akan terasa mudah.
