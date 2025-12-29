# 04. Bagaimana Cara Kerjanya? (The Syntax) 🔧

### Syntax Eager Loading
Gunakan `with(['nama_relasi'])`.

```php
// Single Relation
$products = Product::with('category')->get();

// Multiple Relations
$products = Product::with(['category', 'reviews', 'seller'])->get();

// Nested Relation (Relasi di dalam Relasi)
// Ambil Transaksi, User-nya, dan Profil si User itu
$transactions = Transaction::with('user.profile')->get();
```

### Syntax Pagination
Terlalu mudah sampai bikin curiga.

```php
// Controller
$products = Product::paginate(10); // 10 data per halaman
```

Laravel otomatis akan menghasilkan JSON response seperti ini:

```json
{
   "data": [... 10 produk ...],
   "current_page": 1,
   "last_page": 50,
   "per_page": 10,
   "total": 500,
   "next_page_url": "http://.../api/products?page=2"
}
```

Frontend tinggal baca `next_page_url` buat tombol "Next".
Canggih kan?
