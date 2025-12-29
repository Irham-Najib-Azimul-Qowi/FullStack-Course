# 04. Bagaimana Cara Kerjanya di Laravel? ⚙️

Kita akan mempraktekkan alur membuat satu halaman menggunakan MVC.
Urutannya selalu begini: **R - C - V**.

### 1. Route (Pintu Gerbang)
Kita daftarkan alamat URL baru. "Kalau ada yang ketik `/halo`, panggil Controller Halo."
*Lokasi: `routes/web.php`*

```php
use App\Http\Controllers\HaloController;

Route::get('/halo', [HaloController::class, 'index']);
```

### 2. Controller (Manajer)
Kita buat file Controller baru.
*Lokasi: `app/Http/Controllers/HaloController.php`*

```php
namespace App\Http\Controllers;

class HaloController extends Controller
{
    public function index()
    {
        $nama = "Budi"; // Ceritanya ambil dari Model
        return view('sapaan', ['dataNama' => $nama]);
    }
}
```
Perhatikan: Controller menyiapkan data `$nama`, lalu melemparnya ke View.

### 3. View (Wajah)
Kita buat file tampilan.
*Lokasi: `resources/views/sapaan.blade.php`*

```html
<h1>Selamat Datang, {{ $dataNama }}!</h1>
```

---

### Apa yang terjadi saat kode dijalankan?
1. User ketik `/halo`.
2. Laravel ngecek Route. "Oh, ini tugasnya `HaloController` function `index`."
3. `HaloController` jalan. Dia set `$nama = "Budi"`.
4. Dia panggil `view('sapaan')` sambil bawa oleh-oleh `dataNama`.
5. `sapaan.blade.php` menangkap `dataNama`, lalu mencetaknya ke layar.
6. User melihat tulisan "Selamat Datang, Budi!".

Simpel, rapi, terstruktur.
