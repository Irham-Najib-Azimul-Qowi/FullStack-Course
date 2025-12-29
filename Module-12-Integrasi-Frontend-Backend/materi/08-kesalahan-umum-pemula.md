# 08. Kesalahan Umum Pemula ⚠️

### 1. `e.preventDefault()` Lupa Ditulis 🛑
Saat submit form, halaman browser secara default akan me-reload (sifat bawaan HTML zaman purba).
Di React, reloading itu HARAM. State akan hilang.
Makanya **WAJIB** tulis `e.preventDefault()` di baris pertama function `onSubmit`.

### 2. CORS Error Abadi 🔴
Sudah config cors, tapi masih error?
Coba restart server backend (`Ctrl+C` lalu `php artisan serve`). Config Laravel kadang di-cache.
Atau coba hapus cache: `php artisan config:cache`.

### 3. response.data.data 📦
Axios membungkus response di dalam objek `.data`.
Laravel (kalau pakai format standar kita) juga membungkus data di dalam properti `.data`.
Jadi untuk mengakses list produk, kodenya jadi: `response.data.data`.
Banyak pemula cuma tulis `response.data`, lalu bingung kenapa array-nya kosong/undefined.
`console.log(response)` adalah kuncinya. Lihat dulu bentuk objeknya.

### 4. Token Tidak Tersimpan 🕳️
Login berhasil, tapi pas pindah halaman diminta login lagi.
Cek `Application` -> `Local Storage` di Inspector Chrome.
Apakah tokennya ada?
Kalau gak ada, berarti `localStorage.setItem` kamu salah kode atau salah tempat.
