# 04. Bagaimana Cara Kerjanya? (API Routes) 🛣️

### 1. Pintu Belakang: `api.php`
Di Laravel, kita tidak pakai `routes/web.php` lagi.
Kita pakai `routes/api.php`.

Apa bedanya?
- **Web**: Punya Session, Punya Cookie, Proteksi CSRF (Ribet buat API).
- **API**: Stateless, Ringan, Tidak peduli Session.

### 2. Membuat API Pertama
Buka `routes/api.php`.
```php
use Illuminate\Support\Facades\Route;

Route::get('/hello', function () {
    return [
       "message" => "Halo, ini API pertamaku!",
       "status" => "Sukses"
    ];
});
```

### 3. Cara Mengakses (Tes)
Jangan pakai Browser. Pakai **Postman** (atau Thunder Client di VS Code).
1.  URL: `http://localhost:8000/api/hello`
    *(Perhatikan ada prefix `/api` otomatis dari Laravel)*.
2.  Method: `GET`.
3.  Klik SEND.

**Hasilnya (JSON):**
```json
{
  "message": "Halo, ini API pertamaku!",
  "status": "Sukses"
}
```

Selamat! Kamu baru saja membuat server yang berbicara bahasa mesin.
