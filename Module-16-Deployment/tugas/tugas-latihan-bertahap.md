# Tugas Latihan: DevOps Engineer 👷

Karena deployment butuh server berbayar, kita latihan simulasi "Build & Prepare" saja.

---

## Misi 1: Build Frontend Artifact 📦
1.  Di folder `nexa-store-frontend`.
2.  Jalankan `npm run build`.
3.  Cek folder `dist`.
4.  Coba buka `dist/index.html` di browser.
    - (Kemungkinan blank putih karena butuh server statis, tapi pastikan file-nya ada).
5.  Install `serve` global: `npm install -g serve`.
6.  Jalankan `serve -s dist`.
7.  Buka localhost yang dikasih. Aplikasi React versi Production harusnya jalan!

## Misi 2: Prepare Backend Artifact 🐘
1.  Di folder `nexa-store`.
2.  Jalankan `php artisan config:cache`, `route:cache`, `view:cache`.
3.  Rasakan betapa cepatnya Laravel saat mode cache aktif.
4.  (Jangan lupa `php artisan optimize:clear` lagi pas mau ngoding development).

## Misi 3: Secure The Code 🔒
1.  Cek file `.gitignore`.
2.  Pastikan:
    - `/vendor`
    - `/node_modules`
    - `.env`
    - `/storage/*.key`
    ...semuanya ada di ignore list.
3.  Simulasikan `git add .` dan `git commit`. Pastikan file rahasia tidak ikut masuk.

---

## checklist Keberhasilan ✅
- [ ] Saya bisa menghasilkan folder `dist` (Production Ready Frontend).
- [ ] Saya tahu cara me-reset cache Laravel.
- [ ] Saya paham file apa saja yang haram di-upload ke GitHub.

Siapapun bisa nulis kode.
Tapi cuma pro yang bisa mengirimkan kode itu sampai ke tangan user dengan selamat.
