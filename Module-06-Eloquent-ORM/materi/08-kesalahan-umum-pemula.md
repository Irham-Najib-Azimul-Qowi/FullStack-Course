# 08. Kesalahan Umum Pemula ⚠️

Eloquent itu sakti, tapi kalau diajak ngebut ugal-ugalan, bisa kecelakaan.

### 1. Mass Assignment Error (Add [name] to fillable) 🛡️
Saat kamu coba simpan data pakai cara cepat:
`Product::create(['name' => 'Baju']);`

Pasti error: *"Add [name] to fillable property to allow mass assignment."*
**Kenapa?** Eloquent melindungi database supaya user tidak iseng mengisi kolom rahasia (misal: `is_admin`).
**Solusi:** Buka `app/Models/Product.php`, tambahkan:
```php
protected $fillable = ['name', 'price', 'stock', 'description'];
```
Ini artinya: "Kolom-kolom ini aman, boleh diisi sekaligus."

### 2. N+1 Problem (Pembunuh Performa) 🐢
(Ini sekilas saja untuk pengetahuan).
Kalau kamu meloop 100 produk, dan di dalam loop itu kamu panggil relasi Database lagi.
Maka Laravel akan melakukan 101 kali query ke database. Website jadi LEMOT banget.
**Solusi**: Pakai `with()`. (Kita pelajari di modul Performance nanti).

### 3. Salah Nama Tabel 👻
Model `Product` akan otomatis mencari tabel `products` (jamak, huruf kecil).
Kalau nama tabelmu `tb_produk`, Laravel gak bakal nemu.
**Solusi**: Ikuti standar penamaan Laravel (Inggris, Jamak). Atau set manual di Model:
`protected $table = 'tb_produk';`

### 4. Lupa `use App\Models\Product`
Ini klasik.
`Class 'Product' not found`.
Jangan panik. Scroll ke paling atas file Controller, pastikan ada `use` nya.
