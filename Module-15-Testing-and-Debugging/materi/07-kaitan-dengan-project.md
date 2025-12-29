# 07. Kaitan dengan Project: Tes API Nexa Store 🛒

### Misi Hari Ini: "Quality Assurance"

Kita akan memastikan API Produk kita aman.

1.  **ProductListTest**:
    - Pastikan user bisa melihat list produk (`GET /api/products`).
    - Pastikan status 200.
    - Pastikan struktur JSON benar (ada `data`).

2.  **ProductCreateTest** (Protected):
    - Pastikan Guest (yang belum login) **DITOLAK** saat mau tambah produk (`POST /api/products` -> 401).
    - Pastikan Admin (yang sudah login) **BOLEH** tambah produk (`POST /api/products` -> 201).

### Kode Intip (`tests/Feature/ProductTest.php`)
```php
test('guest cannot create product', function () {
    postJson('/api/products', [])
        ->assertStatus(401); // Mantap!
});

test('authenticated user can create product', function () {
    $user = User::factory()->create();
    
    // ActingAs = Pura-pura login sebagai user ini
    $response = actingAs($user)
        ->postJson('/api/products', [
            'name' => 'Produk Baru',
            'price' => 50000,
            'stock' => 10
        ]);
        
    $response->assertStatus(201);
});
```
Dengan menulis ini, kamu menjamin bahwa fitur Proteksi (Modul 8) benar-benar bekerja.
