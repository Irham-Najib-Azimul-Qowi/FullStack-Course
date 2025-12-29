# 06. Contoh Real Dunia Kerja: Filter & Pencarian 🔍

Di Nexa Store, admin tidak cuma mau "Lihat Semua Barang".
Admin mau:
*"Tampilkan barang yang harganya di bawah 1 juta, urutkan dari yang termurah, dan yang stoknya masih ada."*

Kalau pakai SQL Manual:
`SELECT * FROM products WHERE price < 1000000 AND stock > 0 ORDER BY price ASC;`

Kalau pakai Eloquent (di ProductController):

```php
public function index() {
    $products = Product::where('price', '<', 1000000)
                        ->where('stock', '>', 0)
                        ->orderBy('price', 'asc')
                        ->get();
    
    return view('products.index', ['list' => $products]);
}
```

### Chain Methods (Rantai Method) ⛓️
Lihat tanda `->` yang bersambung-sambung itu?
Itu namanya **Chaining**.
Kamu bisa menyambung logic sepanjang gerbong kereta.

- `->take(10)` : Cuma ambil 10.
- `->skip(5)` : Lewati 5 data pertama.
- `->count()` : Hitung jumlahnya (jangan ambil datanya).

Inilah yang membuat Eloquent sangat powerful untuk fitur Pencarian & Filter di Toko Online.
