# 08. Kesalahan Umum Pemula ⚠️

Saat baru belajar MVC, godaan terbesar adalah: "Ah, ribet. Taruh sini aja deh."
Jangan lakukan dosa-dosa ini:

### 1. Logic di View (Haram!) 💣
Jangan menghitung data di Blade.
❌ **Salah:**
```html
<!-- Di file blade -->
<h1>Total: {{ $harga * 50 + 2000 }}</h1>
```
✅ **Benar:**
Hitung dulu di Controller: `$total = $harga * 50 + 2000;`
Lalu di Blade cuma: `{{ $total }}`.
Biarkan View tetap "bodoh". Dia cuma tukang nampilin.

### 2. Logic di Route (Route Closure) 🛑
Di Modul 3, kita nulis function di `routes/web.php`.
ITU CUMA UNTUK LATIHAN.
Di aplikasi asli, Route tidak boleh berisi logic. Route harusnya cuma sebaris (memanggil Controller).
❌ **Salah:** `Route::get('/', function() { ...banyak kode... });`
✅ **Benar:** `Route::get('/', [HomeController::class, 'index']);`

### 3. Typo Nama Controller 👻
- Di file: `ProductControler` (L-nya satu).
- Di Route: `ProductController` (L-nya dua).
Error: `Target class not exist`.
Telitilah dalam mengetik nama Class. Gunakan Autocomplete di VS Code.

### 4. Lupa `use` Class 🥶
Saat pakai `[ProductController::class, 'index']` di Route,
Jangan lupa tambahkan `use App\Http\Controllers\ProductController;` di paling atas file.
Kalau tidak, Laravel bingung "ProductController" itu siapa.
