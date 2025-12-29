# 06. Contoh Real Dunia Kerja: Proteksi & Logout 🛡️

Login doang gak cukup. Kita harus memproteksi Endpoint dan fitur Logout.

### 1. Logout (Hancurkan Token)
Kenapa harus logout? Supaya kalau HP user hilang, token di HP itu jadi sampah (gak valid).

```php
// Di AuthController
public function logout(Request $request) {
    // Hapus token yang SEDANG dipakai
    $request->user()->currentAccessToken()->delete();

    return response()->json(['message' => 'Logout Sukses']);
}
```

### 2. Grouping Routes (Middleware)
Di `routes/api.php`, kita kelompokkan route yang BAHAYA.

```php
// Route Publik (Bisa diakses siapa saja)
Route::post('/login', [AuthController::class, 'login']);
Route::post('/register', [AuthController::class, 'register']);

// Route Private (Harus bawa Token)
Route::middleware('auth:sanctum')->group(function () {
    Route::post('/logout', [AuthController::class, 'logout']);
    
    // Produk - Admin only? (Nanti kita pelajari Role)
    Route::post('/products', [ProductController::class, 'store']);
    Route::delete('/products/{id}', [ProductController::class, 'destroy']);
    
    // User Profile
    Route::get('/user', function (Request $request) {
        return $request->user();
    });
});
```

### Efeknya:
Kalau Hacker coba tembak `POST /api/products` tanpa token:
Laravel langsung teriak: **Error 401 Unauthorized**.
Data kita aman! 😎
