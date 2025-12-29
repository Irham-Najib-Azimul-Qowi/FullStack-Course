# 07. Kaitan dengan Project: Membuka Gerbang Digital Nexa Store 🌐

Aplikasi Nexa Store kita mulai berevolusi.
Kita tidak lagi mengandalkan tampilan Blade. Kita akan menyiapkan data untuk React JS (Modul 10 nanti).

### Misi Hari Ini: "Product API"

1.  **Buat Controller**: `php artisan make:controller Api/ProductController`
2.  **Pindahkan Logic**: Copy logic dari `ProductController` lama (Modul 6), tapi ubah `return view(...)` menjadi `return response()->json(...)`.
3.  **Standarisasi**: Gunakan format `meta` dan `data` seperti di Materi 06.

### Kode Final: `app/Http/Controllers/Api/ProductController.php`

```php
public function index()
{
    $products = Product::all();
    return response()->json([
        'meta' => [
            'code' => 200,
            'status' => 'success',
            'message' => 'Product list fetched'
        ],
        'data' => $products
    ]);
}
```

### Daftarkan Route
Di `routes/api.php`:
`Route::get('/products', [App\Http\Controllers\Api\ProductController::class, 'index']);`

Sekarang, coba kamu buka Postman.
Hit `GET http://127.0.0.1:8000/api/products`.
Jika keluar JSON cantik berisi daftar produkmu, kamu sukes.
Backend kamu sudah siap dikonsumsi oleh React, Vue, Android, atau siapapun!
