# 06. Contoh Real Dunia Kerja: Mengirim Data Banyak (Array) 📦

Di Nexa Store, kita tidak cuma mengirim satu kata (String). Kita mengirim **Daftar Barang** (Array).

### Skenario: Halaman Katalog Produk
Controller harus mengirim data 3 sepatu ke View.

### 1. ProductController.php
```php
public function index() {
    // Ceritanya ini data dari Database
    $products = [
        ['name' => 'Nike Air Jordan', 'price' => 5000000],
        ['name' => 'Adidas Yeezy', 'price' => 4500000],
        ['name' => 'Ventela Public', 'price' => 300000],
    ];

    // Kita kirim array itu dengan kunci 'barang_jualan'
    return view('products.index', ['barang_jualan' => $products]);
}
```

### 2. View (products/index.blade.php)
Kita terima paketnya, lalu kita **LOOPING**.

```html
<h1>Katalog Sepatu</h1>

@foreach($barang_jualan as $item)
    <div class="card">
        <h3>{{ $item['name'] }}</h3>
        <p>Harga: Rp {{ number_format($item['price']) }}</p>
    </div>
@endforeach
```

### Tips Profesional ✨
Lihat cara kita menamai variabel:
- Di Controller: `$products` (Bahasa Inggris, Plural/Jamak).
- Di View (`foreach`): `$item` (Singular/Tunggal).
Ini adalah **Naming Convention** (Aturan Penamaan) yang baik. Memudahkan orang lain membaca kodemu.
