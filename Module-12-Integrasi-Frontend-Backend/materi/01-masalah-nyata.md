# 01. Cerita Masalah Nyata 😫

## "Dilarang Masuk!" (CORS Error)

Saat kamu pertama kali mencoba nembak API Laravel (`localhost:8000`) dari React (`localhost:5173`), kamu pasti kena tampar Browser:

🔴 **Access to fetch has been blocked by CORS policy**

### Kenapa?
Browser itu paranoid.
Dia melihat `localhost:5173` mau ambil data dari `localhost:8000`.
Beda port = Beda Rumah.
Browser takut React adalah website jahat yang mau mencuri data dari server Laravel.

### Solusi: Surat Izin (CORS Header)
Backend (Laravel) harus memberi surat izin resmi:
*"Wahai Browser, saya mengizinkan `localhost:5173` untuk mengambil data saya."*
Di Laravel, ini diatur di `config/cors.php`.

---

## Masalah 2: Frontend itu Amnesia
Setelah user login sukses dan dapat token `1|AbCdEfG...`.
Kalau halaman di-refresh, React **LUPA** segalanya. State kembali kosong.
User harus login ulang tiap detik. Menyebalkan!

### Solusi: Local Storage 📦
Kita harus menyimpan token itu di "Saku Celana" Browser (Local Storage atau Cookie).
Setiap kali React bangun tidur (refresh atau buka baru), dia harus:
1.  Cek saku celana.
2.  Ada token? Ambil.
3.  Pakai token itu buat request data.

Inilah dua tantangan utama integrasi.
