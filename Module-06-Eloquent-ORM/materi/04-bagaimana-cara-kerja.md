# 04. Bagaimana Cara Kerjanya? (CRUD) ⚙️

Ini adalah "Jurus Dasar" yang akan kamu pakai seumur hidup.
Hafalkan 4 mantra ini: **C-R-U-D**.

### 1. Create (Simpan Baru)
```php
$sepatu = new Product(); // Bikin objek kosong
$sepatu->name = "Nike Air"; // Isi data
$sepatu->price = 500000;
$sepatu->save(); // Simpan ke DB
```
*Artinya: Memasukkan baris baru ke tabel.*

### 2. Read (Baca Data)
```php
// Ambil SEMUA
$all = Product::all();

// Ambil SATU berdasarkan ID
$satu = Product::find(1);

// Ambil dengan Filter (WHERE)
$murah = Product::where('price', '<', 50000)->get();
```

### 3. Update (Ubah Data)
```php
$sepatu = Product::find(1); // Cari dulu barangnya
$sepatu->price = 600000; // Ubah datanya di memori
$sepatu->save(); // Simpan perubahan ke DB
```

### 4. Delete (Hapus Data)
```php
$sepatu = Product::find(1); // Cari dulu
$sepatu->delete(); // Hapus selamanya
```

---

### Dimana Nulis Kode Ini?
Biasanya di **Controller**.
1. Controller terima input dari Form.
2. Controller panggil Eloquent (Create/Update).
3. Controller return sukses ke View.

Jangan tulis ini di View ya! Ingat prinsip MVC.
Logic database itu tugasnya Backend (Controller/Model).
