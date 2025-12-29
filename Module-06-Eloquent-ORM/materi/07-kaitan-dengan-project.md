# 07. Kaitan dengan Project: Membaca Gudang Nexa Store 🏬

Di Modul 4, kita pakai "Dummy Data" (Array).
Sekarang, saatnya kita ambil data **ASLI** dari Database yang kita buat di Modul 5.

### 1. Buat Model Product
Kalau belum ada, buat dulu:
`php artisan make:model Product`

### 2. Isi Data Palsu (Seeding)
Supaya ada yang ditampilkan, mari kita isi tabel `products` kita dengan data dummy pakai Seeder (ingat materi Modul 5).
Isi minimal 5 produk.

### 3. Update ProductController
Buka `app/Http/Controllers/ProductController.php`.
Hapus dummy array kemarin. Ganti dengan Eloquent.

```php
use App\Models\Product; // Jangan lupa ini!

public function index() {
    // Ambil data asli dari DB
    $products = Product::all();

    // Kirim ke View (View-nya GAK PERLU DIUBAH! Keren kan?)
    return view('products.index', ['list' => $products]);
}
```

### 4. Hasilnya
Refresh halaman `/products` di browser.
Yang muncul bukan lagi data hardcode. Tapi data dari MySQL.
Kalau kamu tambah data di PHPMyAdmin, lalu refresh browser, datanya ikut nambah.

Inilah **Dynamic Web Application**.
Website yang kontennya hidup, berubah sesuai isi database.
