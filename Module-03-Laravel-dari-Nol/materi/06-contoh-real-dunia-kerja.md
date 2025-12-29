# 06. Contoh Real Dunia Kerja: Halaman Menu Restoran 🍽️

Di dunia nyata, kita tidak hardcode HTML di setiap file. Kita pakai **Blade Templating**.
Blade itu fitur Laravel untuk bikin HTML jadi "pintar".

### Kasus: Daftar Menu
Kita punya data menu: Nasi Goreng, Mie Goreng, Es Teh.
Kita mau tampilkan itu di tabel.

### 1. Routes (web.php)
Kita kirim datanya dari sini (Ceritanya ini gantiin Database dulu).

```php
Route::get('/menu', function () {
    $daftarMenu = ['Nasi Goreng', 'Mie Goreng', 'Es Teh Manis'];
    $harga = 15000;

    return view('resto.menu', [
        'makanan' => $daftarMenu,
        'harga' => $harga
    ]);
});
```

### 2. View (resources/views/resto/menu.blade.php)
Buat folder `resto`, lalu buat file `menu.blade.php`.

```html
<h1>Daftar Menu Restoran Kita</h1>
<p>Harga Serba: Rp {{ number_format($harga) }}</p>

<ul>
    @foreach($makanan as $item)
        <li>{{ $item }}</li>
    @endforeach
</ul>

@if($harga < 20000)
    <div style="background: yellow">LAGI PROMO MURAH LHO!</div>
@endif
```

### Bedanya dengan PHP Biasa?
- Pakai `{{ $variabel }}` bukan `<?php echo $variabel; ?>`. (Lebih pendeek!).
- Pakai `@foreach` bukan `<?php foreach(...): ?>`.
- Pakai `@if` bukan `<?php if(...): ?>`.

Blade membuat kode tampilan kita bersih dari "sampah" tag PHP.
Desainer frontend pun bisa membacanya dengan mudah.
