# Tugas Latihan: Instalasi & First Route 🛠️

Tugas ini BUKAN main-main.
Kamu harus berhasil menginstall Laravel. Kalau gagal, kamu tidak bisa lanjut ke Modul 4-17.

---

## Misi 1: Instalasi Sukses ✅
1.  Install Composer.
2.  Install Project Laravel baru di `C:\xampp\htdocs\latihan-laravel`.
3.  Jalankan `php artisan serve`.
4.  Pastikan bisa dibuka di browser.

## Misi 2: Profil Diri (Route & View) 👤
Buat halaman bio kamu sendiri.
1.  Buat Route `/profile`.
2.  Buat View `profile.blade.php` di folder views.
3.  Isinya:
    - Foto kamu (pakai tag `<img>`).
    - Nama, Hobi, Cita-cita.
    - Pakai CSS biar fotonya bulat (border-radius).

## Misi 3: The Calculator Route 🧮
Coba main logic di Route (tanpa view dulu).
```php
Route::get('/hitung/{angka1}/{angka2}', function ($a, $b) {
    $hasil = $a + $b;
    return "Hasil penjumlahan " . $a . " + " . $b . " = " . $hasil;
});
```
Coba akses: `.../hitung/10/5`.
Apakah muncul angka 15?

## Bukti Lulus
Kamu lulus modul ini jika: **Logo Laravel muncul di browser kamu.**
Jika masih error, jangan lanjut dulu. Cari solusi di Google / StackOverflow sampai berhasil.
Mental "Problem Solver" kamu diuji di sini.
