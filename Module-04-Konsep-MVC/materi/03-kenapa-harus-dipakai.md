# 03. Kenapa Harus Dipakai? (Separation Of Concerns) 🧩

Kenapa programmer seluruh dunia sepakat pakai MVC?
Bukan karena keren. Tapi karena **Separation of Concerns** (Pemisahan Tanggung Jawab).

### 1. Easier Maintenance (Gampang Dirawat) 🛠️
Kamu mau ubah desain tombol "Beli" jadi warna pink?
- **Tanpa MVC**: Kamu harus buka file ribuan baris, cari di mana HTML tombolnya nyelip di antara kode PHP.
- **Dengan MVC**: Kamu langsung buka folder `Views`. Ubah 1 baris CSS. Selesai. Logic tidak tersentuh. Aman.

### 2. Parallel Development (Kerja Bareng) 🤝
Di tim Nexa Store nanti:
- **Si A (Frontend)** fokus bikin View yang cantik di `resources/views`.
- **Si B (Backend)** fokus bikin Controller yang canggih di `app/Http/Controllers`.
Mereka bisa kerja di jam yang sama, di fitur yang sama, tanpa tabrakan file.

### 3. Reusability (Bisa Dipakai Ulang) ♻️
Katakanlah kita punya logika "Menghitung Diskon".
Kita taruh di **Controller** atau **Model**.
Nanti, logika itu bisa dipanggil dari Halaman Web, DAN juga bisa dipanggil dari Aplikasi Android (API).
Satu kode otak, untuk banyak wajah.

---

## Kalau Tidak Pakai MVC? (The "Fat Controller" Problem)
Pemula sering melakukan kesalahan: **Menaruh semua logic di Controller.**
Controller jadi gemuk (Fat Controller), View jadi kurus.
Itu juga salah.
MVC mengajarkan keseimbangan.
- View: Tampilkan.
- Controller: Atur lalu lintas.
- Model: Olah data.
Jangan suruh Polisi Lalu Lintas (Controller) untuk mengaspal jalan (Logic berat). Biar Tukang Aspal (Service/Model) yang kerja.
