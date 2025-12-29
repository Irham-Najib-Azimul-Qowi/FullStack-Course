# 01. Cerita Masalah Nyata 😫

## Kisah Toko "Serba Ada" yang Ambruk

Bayangkan kamu punya toko.
Tapi kamu tidak punya karyawan spesialis.
Satu orang (si Ujang) mengerjakan SEMUANYA di satu meja kasir:
- Dia terima uang.
- Dia lari ke belakang masak nasi goreng.
- Dia lari ke depan ngecat tembok.
- Dia lari ke gudang ngambil beras.

### Masalah 1: Macet Total 🛑
Saat Ujang sedang masak, antrian kasir macet.
Saat Ujang sedang ngecat tembok, masakan gosong.

Di kodingan, ini terjadi kalau kamu menaruh Logic (Masak), Tampilan (Ngecat), dan Database (Gudang) di satu file `index.php`.
File itu jadi ribuan baris. Pusing bacanya.

### Masalah 2: Susah diganti Karyawan 🔄
Kalau si Ujang sakit, toko tutup.
Karena tidak ada orang lain yang bisa ngerjain semuanya sekaligus.

Kalau kodinganmu berantakan, dan kamu resign dari kantor.
Programmer penggantimu akan menangis darah meliat kodemu. "Ini logic diskon nyelip di antara kode warna tombol? Gila!"

### Masalah 3: Bentrok Kerja (Conflict) ⚔️
Kalau kamu kerja tim.
- Si A mau ubah warna tombol (Frontend).
- Si B mau ubah rumus diskon (Backend).
Karena filenya cuma satu (`index.php`), saat disimpan... **BENTROK**. Kode Si A menimpa Si B. Perang dunia.

---

## Solusi: Spesialisasi Tugas (MVC) 💡

Kita pecat Si Ujang. Kita ganti dengan 3 Karyawan Spesialis:
1.  **Mbak Ve (View)**: Cuma urus tampilan & dekorasi. Nggak boleh masak.
2.  **Mas Co (Controller)**: Cuma urus pesanan & instruksi. Nggak boleh masuk gudang.
3.  **Pak Mo (Model)**: Cuma urus gudang & data. Nggak boleh ketemu pelanggan.

Mereka kerja estafet.
Hasilnya: Toko rapi, cepat, dan kalau Mbak Ve sakit, tinggal cari dekorator baru tanpa ganggu dapur.
Itulah MVC.
