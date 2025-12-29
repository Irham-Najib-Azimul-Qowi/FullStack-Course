# 05. Contoh Sederhana: AuthController 🕹️

Kita buat controller khusus untuk urusan masuk keluar.
`php artisan make:controller Api/AuthController`

### 1. Isi Controller

```php
namespace App\Http\Controllers\Api;
use App\Http\Controllers\Controller;
use Illuminate\Http\Request;
use App\Models\User;
use Illuminate\Support\Facades\Hash;

class AuthController extends Controller 
{
    public function login(Request $request) {
        // 1. Validasi Input
        $request->validate([
            'email' => 'required|email',
            'password' => 'required',
        ]);

        // 2. Cari User
        $user = User::where('email', $request->email)->first();

        // 3. Cek Password
        if (! $user || ! Hash::check($request->password, $user->password)) {
            return response()->json([
                'message' => 'Email atau Password salah'
            ], 401);
        }

        // 4. Bikin Token
        $token = $user->createToken('token-android')->plainTextToken;

        // 5. Kirim
        return response()->json([
            'message' => 'Login sukses',
            'token' => $token,
            'user' => $user
        ], 200);
    }
}
```

### 2. Route Login (Public)
Di `routes/api.php`:
`Route::post('/login', [AuthController::class, 'login']);`

Siapapun boleh coba login, jadi jangan dikasih middleware.
Kalau login sukses, dia dapat Token sakti.
