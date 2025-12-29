# 04. Bagaimana Cara Kerjanya? (The Login Flow) 🔄

Ini alur yang harus kamu tanam di otak.

### 1. Instalasi Sanctum (Sekali Seumur Hidup)
Laravel project baru biasanya sudah ada Sanctum.
Tapi kalau belum:
`composer require laravel/sanctum`
`php artisan vendor:publish --provider="Laravel\Sanctum\SanctumServiceProvider"`
`php artisan migrate`

### 2. Setup Model User
Buka `app/Models/User.php`.
Pastikan ada trait `HasApiTokens`.

```php
use Laravel\Sanctum\HasApiTokens;

class User extends Authenticatable
{
    use HasApiTokens, HasFactory, Notifiable;
}
```

### 3. Login Controller Flow
User kirim POST `/api/login` (email, password).
1.  **Cek User**: Ada gak user dengan email ini?
2.  **Cek Password**: Cocok gak passwordnya? (Pakai `Hash::check`).
3.  **Generate Token**: Kalau cocok, panggil `$user->createToken('nama_token')->plainTextToken`.
4.  **Return**: Kirim token string itu ke User.

### 4. Protected Route Flow
User request GET `/api/products` (bawa token).
1.  **Middleware**: Di Route, kita pasang `middleware('auth:sanctum')`.
2.  **Sanctum**: Cek tokennya valid gak?
    - Valid: Silakan lewat.
    - Gak Valid: STOP! (Error 401 Unauthorized).

Sederhana tapi kuat.
