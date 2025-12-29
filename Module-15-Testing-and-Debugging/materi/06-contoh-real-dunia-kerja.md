# 06. Contoh Real Dunia Kerja: Feature Test Login 🔐

Ini yang paling sering dites. Fitur krusial.

### 1. Buat Test File
`php artisan pest:test LoginTest` (Tanpa --unit, karena ini Feature)

### 2. Tulis Test (`tests/Feature/LoginTest.php`)

```php
use App\Models\User;
use function Pest\Laravel\postJson; // Helper sakti Pest

test('user can login with correct credentials', function () {
    // Arrange: Bikin user dummy di database
    $user = User::factory()->create([
        'email' => 'test@nexastore.com',
        'password' => bcrypt('password123'),
    ]);

    // Act: Tembak API Login
    $response = postJson('/api/login', [
        'email' => 'test@nexastore.com',
        'password' => 'password123',
    ]);

    // Assert: Cek status 200 & Ada Token
    $response->assertStatus(200)
             ->assertJsonStructure(['token', 'user']);
});

test('user cannot login with wrong password', function () {
    // Arrange
    $user = User::factory()->create(['password' => bcrypt('password123')]);

    // Act: Login pakai password ngawur
    $response = postJson('/api/login', [
        'email' => $user->email,
        'password' => 'salah',
    ]);

    // Assert: Cek status 401 Unauthorized
    $response->assertStatus(401);
});
```

### 3. Database Testing (RefreshDatabase)
Agar database aslimu tidak kotor oleh data `User::factory`, tambahkan trait `RefreshDatabase` di file `Pest.php` atau di atas file test.
Trait ini akan menghapus data dummy setelah test selesai. Bersih!
