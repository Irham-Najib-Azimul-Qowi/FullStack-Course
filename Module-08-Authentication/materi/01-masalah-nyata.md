# 01. Cerita Masalah Nyata 😫

## Kenapa Login Biasa Gak Mempan?

Di website biasa (PHP Native/Laravel Blade), saat kita login, server mencatat kita di **SESSION**.
Server ingat: *"Oh, browser Chrome ini adalah Si Budi."*

Tapi API itu **PEMELUPA (Stateless)**.
Saat aplikasi Android request data ke server, server **GAK INGAT** siapa dia.
Meskipun 1 detik lalu dia baru saja login.

### Masalahnya:
Kalau server gak ingat siapa yang request, gimana cara kita tahu kalau yang mau hapus produk itu adalah Admin atau cuma Hacker?

### Solusi: Sistem Tiket (Token) 🎫
Bayangkan masuk ke Dufan (Taman Hiburan).
Di loket depan, kamu bayar (Login).
Kamu dikasih **Gelang Tiket** (Token).

Setiap kali kamu mau naik wahana (Request API), kamu harus **TUNJUKKAN GELANGMU**.
Penjaga wahana gak perlu ingat wajahmu. Dia cuma lihat gelangmu.
- Ada gelang? Boleh masuk.
- Gak ada gelang? Usir.

Itulah cara kerja API Authentication.
Setiap request HARUS membawa Token.
