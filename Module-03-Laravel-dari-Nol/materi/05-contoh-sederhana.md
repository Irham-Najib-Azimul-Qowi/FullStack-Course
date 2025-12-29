# 05. Contoh Sederhana: Hello World di Laravel 👋

Mari kita buat halaman web pertamamu di Laravel.
Ingat aturannya: **Jangan sentuh folder lain selain `routes` dan `resources/views`**.

### Langkah 1: Buka Pintu (Routes)
Buka file `routes/web.php`.
Tambahkan kode ini di paling bawah:

```php
Route::get('/sapa', function () {
    return "Halo, ini website Laravel perdanaku!";
});
```

**Artinya:**
"Hei Laravel, kalau ada user buka alamat `/sapa`, tolong balas dengan teks 'Halo...'."

### Langkah 2: Cek di Browser
Buka chrome, ketik: `http://127.0.0.1:8000/sapa`

**Hasil:**
Layar putih polos dengan tulisan "Halo, ini website Laravel perdanaku!".

---

### Langkah 3: Pakai Tampilan Cantik (View)
Masa cuma teks polos? Jelek. Ayo pakai HTML.

Ubah kodenya jadi begini:

```php
Route::get('/cantik', function () {
    return view('halaman_cantik');
});
```

**Artinya:**
"Kalau user buka `/cantik`, tolong panggil file tampilan bernama `halaman_cantik`."

### Langkah 4: Buat Tampilannya
Buka folder `resources/views`.
Buat file baru: `halaman_cantik.blade.php`.
(Wajib pakai `.blade.php`).

Isi dengan HTML biasa:
```html
<h1>Selamat Datang di Nexa Store!</h1>
<p>Ini adalah halaman uji coba.</p>
<style>
    h1 { color: blue; font-family: sans-serif; }
</style>
```

### Langkah 5: Cek Lagi
Buka `http://127.0.0.1:8000/cantik`

**Hasil:**
Boom! Halaman HTML penuh warna muncul.
Selamat, kamu baru saja menerapkan konsep **Routing & Views**.
