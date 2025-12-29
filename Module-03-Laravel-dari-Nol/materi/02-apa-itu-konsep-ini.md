# 02. Apa Itu "Framework" & Laravel? 🏗️

## Analogi: Membangun Rumah

### Cara Lama (Native PHP)
Kamu beli batu bata, semen, pasir, kayu, paku.
Kamu aduk semen sendiri. Kamu pasang bata satu-satu.
Kamu buat pintu dari batang pohon.
**Hasil:** Rumah jadi lama, bentuknya mungkin miring, dan kalau gempa rubuh.

### Cara Baru (Framework Laravel)
Kamu membeli **Rumah Prefabrikasi (Siap Rakit)**.
- Pondasi sudah dicor beton anti-gempa.
- Tembok sudah berdiri.
- Pipa air dan listrik sudah terpasang standar ISO.
Kamu tinggal masuk, pilih warna cat tembok, dan pasang perabotan.
**Hasil:** Rumah jadi hitungan hari, kokoh, dan aman.

---

## Laravel: The Best PHP Framework

Laravel adalah kerangka kerja PHP terpopuler di dunia.
Kenapa? Karena dia **Sangat Manusiawi**.

Sintaksnya enak dibaca seperti bahasa Inggris.
Contoh:
- Cara lama: `mysqli_query($conn, "SELECT * FROM users WHERE id=1")`
- Cara Laravel: `User::find(1)`

Lihat bedanya? Laravel itu elegan.
Dia menyembunyikan kerumitan di belakang layar, supaya kamu bahagia saat coding (Developer Happiness).

---

## Alat Pendukung (Besties-nya Laravel)

Untuk pakai Laravel, kita butuh 2 asisten:

### 1. Composer 🎼
Ini adalah "Tukang Belanja".
Laravel itu butuh banyak "bahan bangunan" (library).
Kita nggak perlu download satu-satu.
Cukup bilang: *"Composer, tolong install Laravel."*
Dia akan lari ke internet, download ribuan file yang dibutuhkan, dan menyusunnya rapi di foldermu.

### 2. Artisan 🔨
Ini adalah "Tukang Ketik Ajaib".
Daripada kamu klik kanan -> New File -> ketik kode dasar...
Cukup panggil Artisan: *"Hei Artisan, buatkan aku Controller!"*
`php artisan make:controller`
Tring! File sudah jadi lengkap dengan isinya.

Siap bertemu mereka? Lanjut ke Instalasi.
