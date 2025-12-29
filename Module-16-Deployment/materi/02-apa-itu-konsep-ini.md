# 02. Apa Itu Hosting, VPS, & PaaS? ☁️

Ada 3 cara memarkir website di internet.

### 1. Shared Hosting (Kos-Kosan) 🏠
- **Konsep**: Satu komputer dipakai ramai-ramai ribuan orang.
- **Provider**: Niagahoster, Hostinger, DomaiNesia.
- **Cocok Untuk**: Laravel (Backend). Murah (30rb/bulan), ada cPanel (gampang).
- **Kelemahan**: Kalau tetangga sebelah berat, website kita ikutan lemot. Gak bisa install aneh-aneh (Node.js terbatas).

### 2. VPS - Virtual Private Server (Rumah Kontrakan) 🏡
- **Konsep**: Kamu sewa satu "ruangan server" kosong. Bebas mau diapain aja.
- **Provider**: DigitalOcean, Linode, AWS EC2.
- **Cocok Untuk**: Aplikasi besar, butuh settingan khusus.
- **Kelemahan**: Harus bisa Linux Command Line. Mahal maintenance-nya.

### 3. PaaS - Platform as a Service (Hotel) 🏨
- **Konsep**: Kamu bawa koper (kode), mereka urus kamar, listrik, keamanan.
- **Provider**: Vercel (Frontend), Heroku (Backend), Railway.
- **Cocok Untuk**: **React Frontend** (Vercel juara!).
- **Kelemahan**: Versi gratis terbatas, versi berbayar mahal.

---

### Strategi Kita (Hemat & Efektif) 💡
Kita akan menggunakan kombinasi:
1.  **Frontend (React)** -> **Vercel** (Gratis selamanya untuk hobi).
2.  **Backend (Laravel)** -> **Shared Hosting** (Murah meriah) atau **Railway** (Gratis trial).

Ini adalah setup paling umum untuk Freelancer dan Portfolio.
