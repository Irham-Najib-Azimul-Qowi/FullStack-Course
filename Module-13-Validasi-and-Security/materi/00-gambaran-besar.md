# 00. Gambaran Besar: Benteng Pertahanan 🛡️

## Jangan Percaya Siapapun!

Prinsip nomor satu di dunia Security: **"Never Trust User Input"**.
Jangan pernah percaya apa yang diketik user di form login, register, atau tambah produk.

User bisa jadi:
1.  **Polos**: Tidak sengaja salah ketik (Email tanpa @).
2.  **Iseng**: Masukin script aneh buat ngerusak tampilan.
3.  **Jahat (Hacker)**: Masukin kode SQL buat nyuri database.

Di Modul 13 ini, kita akan memasang **FILTER** dan **TAMENG**.
Aplikasi kita tidak hanya "bisa jalan", tapi "bisa bertahan" dari serangan.

### 🎯 Tujuan Modul Ini
Setelah modul ini, kamu akan:
1.  Bisa menolak data sampah (Validasi Laravel).
2.  Bisa menampilkan pesan error yang cantik di React.
3.  Paham serangan XSS (Cross Site Scripting) dan cara mencegahnya.

### 🧩 Apa yang Akan Kita Pelajari?
- **01. Masalah Nyata**: Akibat fatal kalau asal terima data.
- **02. Validation Request**: Cara profesional validasi di Laravel.
- **03. Error Handling**: Menampilkan `422 Unprocessable Entity` di React.
- **04. Security Basics**: Mencegah input HTML berbahaya.

Ingat: **Security bukan fitur tambahan. Security adalah fondasi.**
Aplikasi canggih kalau gampang di-hack = Sampah.
