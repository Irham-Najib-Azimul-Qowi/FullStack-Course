# 05. Contoh Sederhana: Form Request 📝

Mari kita refactor `ProductController` kita.

### 1. Buat Request Class
`php artisan make:request StoreProductRequest`

### 2. Isi Rules (`app/Http/Requests/StoreProductRequest.php`)

```php
public function authorize()
{
    return true; // Ubah jadi true (default false nolak semua orang)
}

public function rules()
{
    return [
        'name' => 'required|string|max:255',
        'price' => 'required|integer|min:1000', // Minimal seribu perak
        'stock' => 'required|integer|min:0',
        'description' => 'nullable|string'
    ];
}

// Optional: Custom Pesan Error
public function messages()
{
    return [
        'name.required' => 'Nama barang wajib diisi dong!',
        'price.min' => 'Harga kemurahan, rugi bandar.',
    ];
}
```

### 3. Pakai di Controller (`ProductController.php`)

```php
// Ganti: Request $request
// Jadi:  StoreProductRequest $request

public function store(StoreProductRequest $request)
{
    // Kalau kode sampai sini, BERARTI SUDAH VALID.
    // Gak perlu if-else validasi manual lagi.
    
    $product = Product::create($request->validated()); 
    // .validated() cuma ngambil data yang lolos filter (aman dari data sampah tambahan)
    
    return response()->json($product, 201);
}
```
Bersih banget kan?
