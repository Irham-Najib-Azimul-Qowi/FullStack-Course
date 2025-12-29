# 05. Contoh Sederhana: Membuat Controller Pertama 🕹️

Jangan buat file Controller manual (Klik Kanan -> New File). Itu cara purba.
Pakailah **ARTISAN**.

### Langkah 1: Buka Terminal
Pastikan terminalmu ada di dalam folder project `nexa-store`.

### Langkah 2: Panggil Tukang
Ketik perintah ini:
`php artisan make:controller HomeController`

*Tring!* Laravel otomatis membuatkan file di:
`app/Http/Controllers/HomeController.php`.
Isinya sudah ada struktur dasarnya.

### Langkah 3: Isi Controllernya
Buka file itu, tambahkan satu fungsi (method) bernama `welcome`.

```php
public function welcome() {
    $judul = "Nexa Store Official";
    return view('welcome_nexa', ['title' => $judul]);
}
```

### Langkah 4: Tancapkan ke Route
Buka `routes/web.php`.

```php
use App\Http\Controllers\HomeController;

Route::get('/', [HomeController::class, 'welcome']);
```

### Langkah 5: Buat View
Buat `resources/views/welcome_nexa.blade.php`.
```html
<h1>{{ $title }}</h1>
<p>Website Toko Terbaik.</p>
```

Sekarang coba buka `localhost:8000`.
Website utamamu sekarang dikendalikan oleh Controller!
