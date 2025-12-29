# 01. Cerita Masalah Nyata 😫

## Tragedi Input Sampah

Bayangkan kamu punya form "Tambah Produk".
Kamu berekspektasi User mengisi:
- Nama: "Sepatu Nike"
- Harga: 500000

Tapi karena tidak ada validasi, User mengisi:
- Nama: (KOSONG)
- Harga: "Lima ratus ribu" (Huruf, bukan Angka)

### Akibatnya:
1.  **Database Error**: MySQL menolak simpan "Lima ratus ribu" ke kolom `INT`. Aplikasi Crash (Error 500).
2.  **Tampilan Rusak**: Kalau nama kosong, di halaman produk jadi bolong.
3.  **Hacking (XSS)**: User mengisi Nama dengan:
    `<script>alert("Hacked!")</script>`
    Saat produk ini ditampilkan di browser orang lain, script itu jalan.
    Hacker bisa mencuri cookie/token user lain!

---

## Solusi: Validasi Berlapis 🍰

Kita harus memasang filter di 2 tempat:

1.  **Frontend (React)**: Filter Validasi Ringan.
    - Input Harga tipe `number`.
    - Input Nama `required`.
    - Ini buat kenyamanan User (Feedback cepat).

2.  **Backend (Laravel)**: Filter Validasi Keras.
    - Cek tipe data.
    - Cek data ganda (Unique).
    - Cek isi script berbahaya.
    - Ini buat keamanan Sistem (Benteng terakhir).

Kalau Frontend ditembus (misal user pakai Postman), Backend tetap menangkapnya.
