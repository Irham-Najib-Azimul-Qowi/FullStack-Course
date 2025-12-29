# 03. Kenapa Harus Dipakai? (Mengenal Sanctum) ⛩️

Sebelum ada Sanctum, bikin API Auth di Laravel itu RIBET.
Kita harus pakai **JWT (JSON Web Token)** manual atau **Passport** (yang berat banget).

### Laravel Sanctum (Penyelamat)
Sanctum dibuat khusus untuk kebutuhan API modern yang sederhana tapi aman.
Dia ringan, gampang dipasang, dan resmi dari Laravel.

### Kenapa Sanctum?
1.  **Ringan**: Gak bikin server berat.
2.  **Mudah**: Cuma butuh beberapa baris kode buat generate token.
3.  **Aman**: Token di-hash di database (mirip password). Jadi kalau database bocor, token aslinya tetap aman.
4.  **SPA Ready**: Support penuh buat React/Vue/Next.js.

### Prinsip Kerjanya
1.  User kirim `email` + `password`.
2.  Server cek DB.
3.  Kalau benar, Server bikin token string panjang: `1|AbCdEfG...`.
4.  Server simpan hash token di tabel `personal_access_tokens`.
5.  Server kasih token string ke User.
6.  User simpan token itu di HP-nya.
7.  Besok kalau User mau request, dia lampirkan token itu di Header.

Simpel kan?
