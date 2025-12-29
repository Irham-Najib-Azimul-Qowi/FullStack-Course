# 02. Apa Itu MVC (Model - View - Controller)? 🏗️

Hafalkan 3 pilar ini sampai mati.

### 1. MODEL (Si Penjaga Data) 🗄️
Tugasnya berhubungan dengan **DATABASE**.
- Mengambil data produk dari tabel.
- Menyimpan data user baru.
- Tidak peduli tampilannya kayak gimana (mau warna merah/biru, bukan urusan dia).
- Di Laravel: Ada di folder `app/Models`.

### 2. VIEW (Si Penampil Wajah) 🎨
Tugasnya berhubungan dengan **HTML & CSS**.
- Menampilkan data ke layar user.
- Membuat tombol, form, warna, animasi.
- Tidak boleh ada mikir logic berat (nggak boleh hitung diskon di sini).
- Di Laravel: Ada di folder `resources/views`.

### 3. CONTROLLER (Si Otak / Manajer) 🧠
Tugasnya **MENGHUBUNGKAN** Model dan View.
- Saat ada request masuk, dia yang mikir.
- "Oh user minta halaman Profile."
- Dia suruh Model: "Ambil data Si Budi dong."
- Model kasih data.
- Dia suruh View: "Nih tampilkan data Budi pakai baju yang bagus."
- Di Laravel: Ada di folder `app/Http/Controllers`.

---

## Alur Kerjanya (Flow) 🔄

User Buka Browser -> Ketik `nexastore.com/produk`

1.  **ROUTE**: "Eh ada tamu mau ke /produk. Panggil Controller Produk!"
2.  **CONTROLLER**: "Oke siyap. Halo **Model**, tolong ambil data semua sepatu."
3.  **MODEL**: Masuk ke Gudang (DB), ambil data sepatu, kasih ke Controller.
4.  **CONTROLLER**: "Sip. Sekarang halo **View**, ini data sepatunya. Tolong bungkus yang cantik."
5.  **VIEW**: Bikin HTML, pasang CSS, tempel data sepatunya. Balikin ke Controller.
6.  **CONTROLLER**: Kirim hasil akhirnya (Response) ke User.

Lihat? Controller tidak kerja fisik. Dia cuma nyuruh-nyuruh.
Tapi dialah yang bertanggung jawab.
