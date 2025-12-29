# 01. Cerita Masalah Nyata 😫

## Kasus: Kasir Supermarket yang "Oon"

Bayangkan kamu punya mesin kasir (Web) yang cuma dibuat pakai HTML.
Ada pelanggan beli:
- Susu (Rp 20.000)
- Roti (Rp 10.000)

**Masalah 1: Tidak Bisa Menghitung**
Karena HTML tidak punya otak, dia tidak bisa menjumlahkan 20k + 10k.
Kamu harus hitung manual pakai kalkulator beras, lalu ketik sendiri "Total: Rp 30.000" di layar.
Kalau pelanggannya beli 100 barang? Mampus.

**Masalah 2: Tidak Bisa Memberi Diskon**
Bos bilang: *"Kalau belanja di atas 50 ribu, diskon 10% ya."*
Mesin kasir HTML tidak mengerti syarat "Kalau".
Kamu harus cek manual lagi. *"Eh ini belanjanya 55 ribu, berarti dapet diskon nggak ya?"*

**Masalah 3: Menyapa Berdasarkan Waktu**
Kamu ingin website menyapa: "Selamat Pagi" kalau jam 7 pagi, dan "Selamat Malam" kalau jam 7 malam.
HTML bisanya cuma nulis satu teks permanen. Jadi kamu harus edit kodenya tiap pagi dan sore.

---

## Solusi: Kita Butuh Bahasa Logika 💡

Kita butuh bahasa pemrograman yang bisa:
1.  **Math**: Menghitung angka (20000 + 10000).
2.  **Logic**: Mengecek kondisi (Jika > 50000, maka potong 10%).
3.  **Dynamic**: Mengecek jam server, lalu pilih teks yang sesuai.

PHP hadir untuk menyelesaikan masalah kebodohan ini.
Dengan PHP, website kita jadi punya IQ.
