# 05. Contoh Sederhana: Playground Eloquent 🎪

Kita tidak perlu bikin Controller dulu buat latihan.
Kita bisa latihan langsung di Route.

### Setup
Pastikan kamu punya Model `Product` dan tabel `products` (dari Modul 5).

### Kode Latihan (routes/web.php)

```php
use App\Models\Product;

Route::get('/latihan-orm', function () {
    
    // 1. TAMBAH DATA (CREATE)
    $p = new Product();
    $p->name = "Indomie Goreng";
    $p->price = 3000;
    $p->stock = 100;
    $p->save();

    // 2. BACA DATA (READ)
    $semuaBarang = Product::all();

    // 3. EDIT DATA (UPDATE)
    // Anggaplah Indomie tadi ID-nya 1
    $indomie = Product::find(1);
    if($indomie) {
        $indomie->price = 3500; // Naik harga
        $indomie->save();
    }

    return $semuaBarang; // Otomatis jadi JSON
});
```

### Cara Tes
1.  Buka `localhost:8000/latihan-orm`.
2.  Refresh halaman beberapa kali.
3.  Setiap kali refresh, datanya nambah kan?
4.  Cek PHPMyAdmin. Datanya beneran masuk!

Inilah kekuatan Eloquent. Kode PHP-mu langsung jadi data asli.
