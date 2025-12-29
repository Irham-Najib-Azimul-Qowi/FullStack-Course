# 05. Contoh Sederhana: API Barang (CRUD) 📦

Mari kita buat API lengkap untuk mengelola Barang.
Anggap kita pakai Model `Product` yang sudah ada.

### Langkah 1: Buat Controller API
`php artisan make:controller Api/ProductController`
(Kita pisahkan di folder `Api` biar rapi).

### Langkah 2: Koding Controller (`app/Http/Controllers/Api/ProductController.php`)

```php
namespace App\Http\Controllers\Api;
use App\Http\Controllers\Controller;
use App\Models\Product;
use Illuminate\Http\Request;

class ProductController extends Controller
{
    // GET (Ambil Semua)
    public function index() {
        return response()->json(Product::all(), 200);
    }

    // POST (Simpan Baru)
    public function store(Request $request) {
        $product = Product::create($request->all());
        return response()->json($product, 201); // 201 = Created
    }

    // GET One (Ambil Satu)
    public function show($id) {
        return response()->json(Product::find($id), 200);
    }
}
```

### Langkah 3: Daftarkan Route (`routes/api.php`)
```php
use App\Http\Controllers\Api\ProductController;

Route::get('/products', [ProductController::class, 'index']);
Route::post('/products', [ProductController::class, 'store']);
Route::get('/products/{id}', [ProductController::class, 'show']);
```

### Langkah 4: Tes di Postman
- **GET** `localhost:8000/api/products` -> Muncul semua barang.
- **POST** `localhost:8000/api/products` -> Masukkan Body (Raw JSON): `{"name": "Tes", "price": 1000}`.
- **GET** `localhost:8000/api/products/1` -> Muncul barang ID 1.

Tanpa HTML. Murni Data. Cepat & Efisien.
