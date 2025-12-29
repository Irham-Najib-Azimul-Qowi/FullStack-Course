# 04. Bagaimana Cara Kerjanya? (The Ritual) 📜

### Ritual Backend (Laravel)
1.  **Clean Up**: Hapus `node_modules` (di backend gak butuh JS build tools di server biasanya).
2.  **Zip It**: Kompres folder project (tanpa folder `vendor`) jadi `.zip`.
3.  **Upload & Extract**: Upload ke File Manager cPanel.
4.  **Database**: Export SQL dari Local, Import ke phpMyAdmin Hosting.
5.  **Config .env**:
    - `APP_ENV=production`
    - `APP_DEBUG=false` (WAJIB!)
    - `DB_HOST`, `DB_USER`, `DB_PASSWORD` sesuaikan hosting.

### Ritual Frontend (React + Vite)
1.  **Set Environment**: Buat file `.env.production`.
    - `VITE_API_URL=https://api.domainkamu.com/api` (Arahkan ke domain hosting backend).
2.  **Build**: Jalankan `npm run build`.
    - Vite akan membuat folder `dist`. Isinya cuma HTML, CSS, JS murni.
3.  **Deploy**:
    - Upload folder `dist` ini ke Vercel/Netlify.
    - Selesai. Vercel otomatis kasih domain `https://project-kamu.vercel.app`.

### The Bridge 🌉
Jangan lupa setting **CORS** di Laravel Backend.
Izinkan domain frontend (`https://project-kamu.vercel.app`) untuk mengakses API.
Kalau lupa, error merah CORS akan menghantuimu lagi.
