# 01. Cerita Masalah Nyata 😫

## Halaman Web yang "Bodoh" & Merepotkan

Bayangkan kita kembali ke tahun 1990-an atau awal 2000-an.
Kamu punya toko sepatu dan ingin membuat website.
Kamu menyewa programmer untuk membuat halaman HTML statis.

### Masalah 1: Update Manual yang Menyiksa 📝
Hari ini harga sepatu "Nike Air" naik dari Rp 500.000 jadi Rp 600.000.
Apa yang terjadi?
Kamu TIDAK BISA mengubahnya sendiri.
1. Kamu harus telepon programmernya.
2. Programmer buka kode file `nike-air.html`.
3. Dia hapus "500.000", ganti jadi "600.000".
4. Dia upload ulang filenya ke server.

Bayangkan kalau kamu punya **1.000 sepatu**. Dan harganya berubah tiap minggu.
Kamu akan bangkrut cuma buat bayar programmer ganti angka.

### Masalah 2: Tidak Ada Personalisasi 👤
Budi masuk ke websitemu. Ani masuk ke websitemu.
Tampilan mereka **100% SAMA**.
Website tidak tahu nama mereka. Website tidak tahu riwayat belanja mereka.
Ini seperti membagikan brosur kertas di lampu merah. Semua orang dapat kertas yang sama. Tidak peduli laki-laki, perempuan, tua, atau muda.

### Masalah 3: Data Tercecer 🗑️
Orderan masuk lewat email. Stok barang dicatat di buku tulis. Komplain pelanggan lewat SMS.
Saat ada order masuk, kamu harus lari ke gudang, cek buku tulis, "Eh stoknya masih ada nggak ya?".
Seringkali kejadian: **Kamu terima uang pembeli, ternyata barangnya habis.**

---

## Solusi yang Dibutuhkan 💡

Kita butuh sistem yang:
1.  **Dinamis**: Harga & Stok bisa diubah admin lewat tombol, tanpa ngoding.
2.  **Pintar**: Kalau Budi login, sapa "Halo Budi". Kalau Ani login, sapa "Halo Ani".
3.  **Terintegrasi**: Saat barang dibeli, stok di database otomatis berkurang.

Inilah alasan lahirnya **Aplikasi Web Modern** (Full Stack Web Application).
Bukan sekadar *Web Pages*, tapi *Web Application*.
