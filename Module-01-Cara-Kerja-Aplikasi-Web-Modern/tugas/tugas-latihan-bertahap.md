# Tugas Latihan: Membuktikan Konsep Client-Server

Teori sudah cukup. Sekarang kita harus melihatnya dengan mata kepala sendiri.

## Tugas 1: The Inspector 🕵️

**Tujuan**: Melihat bukti bahwa website itu terdiri dari HTML (Kerangka), CSS (Baju), dan JS (Otak).

**Langkah-langkah**:
1.  Buka browser Chrome/Edge.
2.  Buka website `google.com`.
3.  Klik Kanan di logo Google -> Pilih **Inspect** (atau Inspeksi).
4.  Akan muncul panel di sebelah kanan/bawah.
5.  Cari kode `<img ... >` yang disorot biru (itu logo Google).
6.  Klik 2x di atribut `src="..."` atau hapus elemen itu (tombol Delete).
7.  **Hasil**: Logo Google hilang dari layarmu!

**Pertanyaan Mental**: Apakah logo Google hilang bagi orang lain di seluruh dunia?
Jawab: **TIDAK**. Kamu cuma menghapus di Client (Browser kamu). Server Google tidak peduli.

---

## Tugas 2: Membedah Network Activity 📡

**Tujuan**: Melihat bentuk asli "Request" dan "Response".

**Langkah-langkah**:
1.  Masih di Inspect Element, pindah ke tab **Network**.
2.  Refresh halaman Google.
3.  Kamu akan melihat ratusan baris muncul cepat sekali. Itu semua adalah file yang dikirim Server ke kamu.
4.  Cari file yang paling atas (biasanya `google.com`).
5.  Klik file itu. Lihat bagian **Headers**.
6.  Cari **Status Code**. Harusnya warnanya hijau, angkanya **200**. Itu artinya "Sukses".
7.  Cari tab **Response**. Itulah kode mentah yang dikirim Server sebelum jadi tampilan cantik.

---

## Tugas 3: Simulasi API (JSON) 📝

**Tujuan**: Melihat data mentah tanpa tampilan cantik.

**Langkah-langkah**:
1.  Buka tab baru.
2.  Ketik alamat ini: `https://jsonplaceholder.typicode.com/posts/1`
3.  Kamu hanya melihat tulisan teks kurung kurawal `{}`.
4.  Itulah **JSON**. Data murni yang dikirim Backend untuk Frontend.
5.  Frontend (React) nanti yang bertugas mempercantik data jelek itu jadi kartu artikel yang enak dibaca.

**Selamat!** Kamu sudah melihat "di balik layar" web.
