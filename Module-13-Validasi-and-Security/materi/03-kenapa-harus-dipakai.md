# 03. Kenapa Harus Dipakai? (UX & Integrity) ✨

### 1. UX yang Manusiawi
Tanpa validasi proper, user akan melihat error aneh seperti `SQLSTATE[23000]: Integrity constraint violation`.
User awam akan panik: *"Waduh, saya merusak website!"*
Dengan validasi, user melihat: *"Maaf, email ini sudah terdaftar."*
Jauh lebih ramah.

### 2. Database Awet Muda
Database adalah aset paling berharga.
Kalau isinya sampah (email palsu, nama kosong, tanggal lahir 0000-00-00), maka:
- Laporan bisnis jadi salah.
- Fitur kirim email massal bakal error.
- Migrasi ke sistem baru bakal neraka.
Validasi menjaga kebersihan "Kolam Data" kita.

### 3. Tidur Nyenyak Anti Hack
Filter `strip_tags` atau `htmlspecialchars` (yang otomatis dilakukan Blade/React) mencegah hacker menyisipkan script jahat.
Kamu gak mau kan website tokomu berubah jadi situs judi online karena ada celah XSS?
