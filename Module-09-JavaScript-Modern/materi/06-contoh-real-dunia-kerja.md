# 06. Contoh Real Dunia Kerja: Menembak API Sendiri 🔫

Kita sudah punya API di `localhost:8000/api/products` (Modul 7).
Tugas kita: Ambil datanya pakai JS, tampilkan di Console Browser.

### Kode JS (Script.js)

```javascript
// URL API Lokal kita
const API_URL = "http://127.0.0.1:8000/api/products";

// Function Ambil Data
const getProducts = async () => {
    console.log("Sedang mengambil data...");
    
    try {
        // 1. Tembak API
        const response = await fetch(API_URL, {
            method: "GET",
            headers: {
                "Accept": "application/json" // Bilang kita mau JSON
            }
        });

        // 2. Cek Status
        if (!response.ok) {
            throw new Error(`HTTP Error! Status: ${response.status}`);
        }

        // 3. Konversi ke JSON
        const result = await response.json();
        
        // 4. Tampilkan data aslinya
        console.log("Berhasil! Ini datanya:", result.data);
        
    } catch (err) {
        console.error("Gagal mengambil data:", err);
    }
};

// Panggil!
getProducts();
```

### Cara Jalaninnya?
Kamu gak bisa jalanin file JS langsung double click.
Kamu harus tempel di file HTML. (Lihat materi selanjutnya).
