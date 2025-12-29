# 06. Contoh Real Dunia Kerja: Format Response Standar 🛡️

Di kantor profesional, kita tidak boleh asal me-return data mentah.
Kita harus punya **Standar Format Response**.
Tujuannya: Biar Frontend Developer tidak bingung.

### Format JSON yang Disepakati (Contoh)
```json
{
  "meta": {
    "code": 200,
    "status": "success",
    "message": "Data ditemukan"
  },
  "data": {
     ... (isi datanya di sini) ...
  }
}
```

### Cara Implementasi (Nexa Store Standard)
Kita buat Helper atau Base Controller, tapi untuk sekarang kita tulis manual dulu biar paham.

```php
public function index() {
    $products = Product::all();
    
    return response()->json([
        'meta' => [
            'code' => 200,
            'status' => 'success',
            'message' => 'List produk berhasil diambil'
        ],
        'data' => $products
    ], 200);
}
```

Dengan membungkus data dalam `meta` dan `data`, aplikasi Frontend akan lebih mudah mendeteksi error.
Kalau `meta.status == 'error'`, Frontend langsung tahu harus menampilkan popup merah.
