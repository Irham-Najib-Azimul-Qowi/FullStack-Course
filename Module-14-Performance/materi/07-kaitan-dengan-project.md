# 07. Kaitan dengan Project: Nexa Store Turbo Mode 🏎️

### Misi Hari Ini: "Optimization"

1.  **ProductController**:
    Saat ini kita pakai `Product::all()`. Ubah jadi pagination.
    ```php
    public function index() {
        // Asumsi Product punya relasi ke User (penjual)
        // Kita juga urutkan dari terbaru
        $products = Product::with('user')
                           ->latest()
                           ->paginate(10); 
                           
        return response()->json($products);
    }
    ```

2.  **React Dashboard**:
    Saat ini React menampilkan semua produk.
    Update `Dashboard.jsx` untuk menangani struktur data Pagination Laravel (`response.data.data` adalah array produknya, `response.data.next_page_url` adalah link selanjutnya).
    Tambahkan tombol "Load More" sederhana di bawah list produk.

3.  **Stress Test**:
    Coba isi database dengan 100 data dummy (pakai Seeder).
    Pastikan yang muncul cuma 10.
    Klik Load More, muncul 10 lagi.
    
Sekarang Nexa Store siap menampung ribuan barang tanpa lemot!
