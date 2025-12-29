# 01. Cerita Masalah Nyata 😫

## Tragedi "It Works on My Machine"

Bayangkan Budi mendeploy aplikasinya.
Dia upload semua folder project ke server, termasuk folder `node_modules` yang besarnya 500MB.
Lalu dia menjalankan perintah: `php artisan serve` di server.

Aplikasi jalan. Budi senang.
Tapi besoknya:
1.  **Server Mati**: Terminal `php artisan serve` ketutup, website mati total.
2.  **Hacking**: Budi lupa mematikan `APP_DEBUG=true`. Saat error, semua password database muncul di layar.
3.  **Lambat**: React masih pakai mode Development. Loadingnya lemot banget karena browser harus download ribuan file kecil.

---

## Solusi: Production Build 🏗️

Deploy itu bukan sekedar "Copy Paste". Ada ritualnya.

1.  **Backend (Laravel)**:
    - Tidak pakai `serve`. Kita pakai Web Server asli (Nginx/Apache).
    - Tidak pakai mode debug. `APP_DEBUG=false`.
    - Folder `vendor` tidak di-upload, tapi di-install ulang di server (`composer install`).

2.  **Frontend (React)**:
    - Tidak upload source code.
    - Kita lakukan **BUILD**: `npm run build`.
    - Hasilnya adalah folder `dist` berisi 1 file HTML dan 1 file JS yang sudah dipadatkan (minify). Kecil dan ngebut.

Localhost adalah tempat "Eksperimen".
Production adalah tempat "Pertunjukan".
Persiapannya beda.
