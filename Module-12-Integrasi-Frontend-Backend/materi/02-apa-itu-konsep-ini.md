# 02. Apa Itu Axios & LocalStorage? 🛠️

Untuk menghubungkan React dan Laravel, kita butuh 2 alat bantu.

### 1. Axios (Kurir Data Profesional) 🚚
Kemarin kita pakai `fetch()`. Itu bawaan browser, gratis, tapi "minimalis".
Kalau error, dia gak bilang (status 404 dianggap sukses).
Kalau mau kirim JSON, harus `JSON.stringify` manual.

**Axios** adalah library pihak ketiga.
- Otomatis ubah JSON.
- Otomatis deteksi error (400/500 langsung masuk `catch`).
- Bisa pasang "Interceptor" (Setiap request otomatis ditempel Token).

Di dunia kerja, 99% React Developer pakai Axios.

### 2. LocalStorage (Gudang Browser) 🗄️
Browser punya laci penyimpanan kecil.
- **Sifat**: Data tidak hilang walau browser ditutup.
- **Kapasitas**: Sekitar 5MB (Cukup banget buat simpan Token teks).
- **Cara Pakai**:
  - Simpan: `localStorage.setItem('token', 'abcde')`
  - Ambil: `localStorage.getItem('token')`
  - Hapus: `localStorage.removeItem('token')`

Kita akan pakai ini untuk menyimpan **Sanctum Token** yang kita dapat dari Laravel.
