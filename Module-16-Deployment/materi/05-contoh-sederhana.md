# 05. Contoh Sederhana: Deploy React ke Vercel 🔼

Ini cara termudah. Gratis. Cepat.

### Syarat:
Project Frontend kamu sudah di-upload ke **GitHub**.

### Langkah-langkah:
1.  Buka [vercel.com](https://vercel.com) dan Daftar (Pakai akun GitHub).
2.  Klik **"Add New..."** -> **"Project"**.
3.  Pilih Repository `nexa-store-frontend` kamu.
4.  Klik **Import**.
5.  **Environment Variables**:
    - Nama: `VITE_API_BASE_URL`
    - Value: `https://api-nexastore.fly.dev` (Contoh kalau backendmu sudah online. Kalau belum, isi dummy dulu gak apa-apa).
6.  Klik **Deploy**.

Tunggu 1 menit.
Boom! 🎆
Vercel akan kasih link: `https://nexa-store-frontend.vercel.app`.
Website kamu sudah live di seluruh dunia (pakai CDN global).
Kalau kamu update kode di GitHub, Vercel otomatis update website-nya. Gila kan?
