# 07. Kaitan dengan Project: Playground JS di Nexa Store 🎮

Sebelum kita masuk React (yang butuh instalasi ribet), kita tes dulu skill JS kita di environment sederhana.

### Misi Hari Ini: "Raw HTML Test"

1.  **Buat File Test**:
    Buka folder `public` di project Laravel `nexa-store`.
    Buat file baru: `test-api.html`.
    (Folder `public` itu bisa diakses langsung via browser tanpa lewat Route Laravel).

2.  **Isi HTML**:
    ```html
    <!DOCTYPE html>
    <html lang="en">
    <head>
        <title>Tes API Nexa Store</title>
    </head>
    <body>
        <h1>Data Produk dari API</h1>
        <ul id="list-produk">Loading...</ul>

        <script>
            // Paste kode JS dari Materi 06 di sini!
            // Tapi modifikasi dikit bagian console.log nya:
            
            const renderToScreen = (products) => {
                const list = document.getElementById('list-produk');
                list.innerHTML = ""; // Kosongkan loading
                
                products.forEach(item => {
                    const li = document.createElement('li');
                    li.textContent = `${item.name} - Rp ${item.price}`;
                    list.appendChild(li);
                });
            }

            // Panggil function renderToScreen(result.data) di dalam try success.
        </script>
    </body>
    </html>
    ```

3.  **Buka di Browser**:
    Akses: `http://127.0.0.1:8000/test-api.html`.
    (Pastikan server `php artisan serve` nyala).

Jika muncul daftar barangmu, berarti browser (Frontend) dan server (Backend) sudah sukses "Bersalaman"! 🤝
