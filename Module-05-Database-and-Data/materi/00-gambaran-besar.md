# 00. Gambaran Besar: Gudang Penyimpanan Abadi 🗄️

## Masalah Amnesia Digital

Sampai di Modul 4, website kita punya penyakit **Amnesia**.
Kamu input data produk, tampil di layar. Tapi begitu server direstart (atau laptop mati), **HILANG SEMUA**.
Kenapa? Karena data itu cuma disimpan di RAM (Memory Sementara/Array).

Di Modul 5 ini, kita akan menyembuhkan penyakit itu.
Kita akan membangun **DATABASE**.
Ini adalah lemari arsip besi yang anti-kebakaran. Laptop meledak pun, datanya (kalau di-backup) aman.

### 🎯 Tujuan Modul Ini
Setelah modul ini, kamu akan:
1.  Paham bedanya Data Sementara (RAM) vs Data Abadi (Disk/DB).
2.  Bisa mendesain Tabel Database yang benar (Schema Design).
3.  Menggunakan fitur canggih Laravel bernama **MIGRATION** (Ini wajib kerja!).

### 🧩 Apa yang Akan Kita Pelajari?
- **01. Masalah Nyata**: Capeknya bikin tabel database manual.
- **02. Apa Itu Database**: Analogi Excel Raksasa.
- **03. Migration**: Cara coding struktur database (Infrastructure as Code).
- **04. Seeder**: Cara mengisi data palsu otomatis (biar nggak input satu-satu).

Ingat: Aplikasi tanpa Database itu cuma pameran.
Aplikasi dengan Database itu **Bisnis**.

Mari kita bangun gudang Nexa Store!
