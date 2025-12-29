# 02. Apa Itu Variabel & Tipe Data? 📦

## Konsep: Kotak Penyimpanan

Bayangkan kamu mau pindahan rumah. Kamu punya banyak barang.
Kamu butuh **KARDUS (Box)** untuk menyimpan barang-barang itu supaya tidak berserakan.

Di PHP, Kardus itu namanya **VARIABLE**.
Tugasnya cuma satu: **Menyimpan Data di Memori Komputer**.

### Aturan Main Kardus (Variable)
1.  Namanya harus diawali dolar `$`. (Contoh: `$nama`, `$harga`, `$stok`).
2.  Namanya tidak boleh pakai spasi. (Gunakan `_` atau `CamelCase`).
3.  Isinya bisa diganti-ganti (Makanya namanya *Variable* = Bervariasi).

---

## Isi Kardus (Tipe Data)

Kardus itu bisa diisi bermacam-macam barang. Di PHP, jenis barangnya disebut **Data Types**:

### 1. String (Teks) 🔡
Kumpulan huruf. Harus diapit kutip `"..."` atau `'...'`.
```php
$nama = "Budi Santoso";
$pesan = 'Halo Dunia';
```

### 2. Integer (Bilangan Bulat) 🔢
Angka tanpa koma. Untuk hitung-hitungan.
```php
$umur = 25;
$stok = 100;
```

### 3. Float / Double (Desimal) 💸
Angka pakai koma (pakai titik `.` di koding).
```php
$harga = 10500.50;
$ipk = 3.85;
```

### 4. Boolean (Saklar Lampu) 💡
Cuma punya dua kondisi: Benar (`true`) atau Salah (`false`).
Ini vital untuk logika "If".
```php
$isLogin = true;
$isMember = false;
```

---

## Kenapa Harus Dibedakan?
Karena kamu **tidak bisa mengkalikan Teks dengan Angka**.
`"Budi" * 10` = Error.
Tapi `1000 * 5` = 5000.

PHP itu cukup pintar. Dia bisa menebak tipe data secara otomatis (Loosely Typed). Tapi kamu harus tetap teliti.
