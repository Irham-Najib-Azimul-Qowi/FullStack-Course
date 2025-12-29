# 08. Kesalahan Umum Pemula ⚠️

Instalasi Laravel adalah "Gerbang Neraka" bagi pemula.
Banyak yang menyerah di sini karena error aneh-aneh.

### 1. `composer is not recognized` 🚫
**Penyebab**: Kamu sudah install Composer, tapi terminal lamamu belum tahu.
**Solusi**: Tutup terminal. Buka terminal baru. Coba lagi.

### 2. `php is not recognized` 🚫
**Penyebab**: Path PHP belum diset di Windows Environment Variable.
**Solusi**:
- Cek setting "Environment Variables" di Windows.
- Pastikan ada path `C:\xampp\php` di bagian `Path`.

### 3. Error 500 saat buka `localhost:8000` 🔥
**Penyebab**: Folder `storage` tidak punya izin tulis (Permission Denied).
**Solusi**: (Jika di Linux/Mac) `chmod -R 777 storage`. Di Windows jarang terjadi, tapi bisa jadi karena antivirus.

### 4. `Target class controller does not exist` 👻
**Penyebab**: Di Laravel 8 ke atas, cara panggil Controller di route beda.
- Salah: `Route::get('/sapa', 'SapaController@index');`
- Benar: `Route::get('/sapa', [SapaController::class, 'index']);`
Jangan ikuti tutorial Youtube tahun 2019. Ikuti dokumentasi resmi atau course ini.

### 5. Lupa `php artisan serve` 🔌
Sudah coding capek-capek, pas dibuka di browser "This site can't be reached".
Ya iyalah, servernya belum dinyalain.
JANGAN TUTUP terminal yang sedang menjalankan `php artisan serve`.
Kalau mau ngetik perintah lain, buka terminal tab baru (New Tab).
