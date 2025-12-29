# Tugas Latihan: The Integrator 🔗

Misi ini adalah yang paling menantang sejauh ini.
Kita akan menghubungkan dua dunia.

---

## Misi 1: API Service Setup 🛠️
1.  Di project `nexa-store-frontend`.
2.  Install axios: `npm install axios`.
3.  Buat file `src/api.js`.
4.  Copy kode interceptor dari Materi 04.
5.  Pastikan `baseURL` mengarah ke Laravel kamu (`http://127.0.0.1:8000/api`).

## Misi 2: Halaman Login (The Gate) 🚪
1.  Buat komponen `Login.jsx`.
2.  Tampilkan Form Email & Password.
3.  Handle `onSubmit`.
    - Panggil `api.post('/login', ...)`
    - Jika sukses, simpan token ke `localStorage`.
    - Redirect (atau ganti state) biar muncul tulisan "Welcome".

## Misi 3: Protected Data (The Treasure) 💎
1.  Buat komponen `Dashboard.jsx`.
2.  Di dalam `useEffect`, panggil `api.get('/products')` (API yang diproteksi di Modul 8).
    - Ingat: Kalau interceptor kamu benar, token akan otomatis menempel.
3.  Tampilkan list produk yang didapat dari API Protected tersebut.
4.  Jika interceptor salah, kamu akan dapat Error 401.

---

## Checklist Keberhasilan ✅
- [ ] Saya bisa Login dari React dan mendapatkan Token.
- [ ] Token tersimpan di Local Storage (cek Inspector Browser).
- [ ] Saya bisa mengambil data dari Route Laravel yang diproteksi `auth:sanctum`.

Jika kamu berhasil melakukan 3 hal di atas...
CONGRATS! 🎉
Kamu resmi adalah seorang **FULL STACK DEVELOPER**.
Kamu bisa membangun sistem Frontend dan Backend yang terintegrasi.
Materi selanjutnya hanyalah pelengkap (validasi, testing, deploy).
Tapi inti dari Full Stack sudah ada di tanganmu.
