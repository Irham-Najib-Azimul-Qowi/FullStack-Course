# 07. Kaitan dengan Project: Nexa Store Go Live 🚀

### Misi Hari Ini: "Launching Day"

Kita akan mensimulasikan deployment. (Kalau kamu tidak punya hosting/VPS, cukup pelajari alurnya).

1.  **Persiapan Backend**:
    - Pastikan semua route API sudah prefix `/api`.
    - Pastikan CORS di `config/cors.php` mengizinkan `*` (atau domain frontend nanti).
    - Commit code ke GitHub.

2.  **Persiapan Frontend**:
    - Buat file `.env.production`.
    - Isi `VITE_API_BASE_URL` dengan URL Backend (bisa pakai `http://xx.xx.xx.xx` kalau VPS, atau domain hosting).
    - Commit code ke GitHub.

3.  **Deployment**:
    - Backend: Upload ke Hosting/Railway.
    - Frontend: Connect Repo GitHub ke Vercel.

4.  **Testing Live**:
    - Buka URL Vercel di HP.
    - Coba Login.
    - Coba scroll produk.
    - Coba logout.

Kalau semua jalan lancar di HP pakai jaringan 4G/Wifi lain...
SELAMAT! ANDA TELAH MELULUSKAN SATU APLIKASI FULL STACK! 🎉
Ini adalah pencapaian besar.
