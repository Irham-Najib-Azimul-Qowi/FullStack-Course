# Tugas Latihan: Security Officer 🛡️

Misi ini akan mengubah aplikasimu dari "Sekedar Jalan" menjadi "Aman dan Nyaman".

---

## Misi 1: The Request Class (Backend) 👮‍♂️
1.  Buat `StoreProductRequest` dan `UpdateProductRequest`.
    - Rules:
        - Name: Required, String, Max 100 char.
        - Price: Required, Integer, Min 1000.
        - Stock: Required, Integer, Min 0.
    - Custom Messages: "Nama produk wajib diisi bos!" (Cuma iseng, tapi biar paham cara kerjanya).
2.  Pasang Request tadi di `ProductController`. Ganti `Request` biasa dengan request class barumu.
3.  Tes di Postman:
    - Kirim data kosong.
    - Pastikan dapat response JSON 422.

## Misi 2: Frontend Error Catcher (Frontend) 🧤
1.  Buat halaman `AddProduct.jsx` di React.
2.  Bikin form sederhana (Nama, Harga, Stok).
3.  Simpan state `errors`.
4.  Pada `catch` axios, simpan `error.response.data.errors` ke state.
5.  Tampilkan pesan error merah di bawah masing-masing input.

## Misi 3: XSS Hunter (Security Check) 🕵️
1.  Coba input Nama Produk dengan: `<b>TEBAL</b>`.
2.  Submit.
3.  Lihat di halaman List Produk.
    - Apakah tulisannya jadi tebal (HTML tereksekusi)? -> **BAHAYA!** ❌
    - Apakah tulisannya muncul `<b>TEBAL</b>` apa adanya? -> **AMAN!** ✅

---

## Checklist Keberhasilan ✅
- [ ] Backend menolak data sampah (422).
- [ ] Frontend menampilkan alasan penolakan dengan jelas.
- [ ] Aplikasi kebal terhadap suntikan HTML sederhana.

Aplikasi yang baik itu seperti Satpam Hotel Bintang 5:
Tegas menolak orang asing (Validasi), tapi tetap sopan (Pesan Error Ramah).
