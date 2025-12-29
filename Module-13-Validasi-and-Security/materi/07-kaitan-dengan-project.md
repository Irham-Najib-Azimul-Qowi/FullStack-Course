# 07. Kaitan dengan Project: "Benteng Nexa" 🏰

### Misi Hari Ini: "Validation Layer"

1.  **Backend Request**:
    - Buat `StoreProductRequest` dan `UpdateProductRequest`.
    - Pasang rules: `name` (unique), `price` (numeric), `stock` (integer).
    - Pasang di `ProductController` (function `store` dan `update`).

2.  **Frontend Form**:
    - Di React, buat halaman `AddProduct.jsx`.
    - Buat form input (Nama, Harga, Stok).
    - Implementasi `try-catch` axios untuk menangkap error 422.
    - Tampilkan pesan error di bawah masing-masing input.

### XSS Test (Uji Nyali) 💀
Coba input Nama Produk dengan:
`<h1 style="color:red; font-size:100px;">NEXA HACKED</h1>`

- **Tanpa React/Blade**: Website hancur, muncul tulisan raksasa.
- **Dengan React/Blade**: Kode itu akan dianggap TEKS BIASA. Browser menampilkan kode HTML-nya apa adanya, tidak dieksekusi.
Aman! React & Laravel sudah melindungimu secara default.

Tapi ingat, jangan pernah men-disable fitur keamanan ini (seperti pakai `{!! $data !!}` di Blade atau `dangerouslySetInnerHTML` di React) kecuali kamu tahu apa yang kamu lakukan.
