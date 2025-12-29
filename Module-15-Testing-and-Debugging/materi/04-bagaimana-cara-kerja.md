# 04. Bagaimana Cara Kerjanya? (AAA Pattern) ⚙️

Setiap Automated Test selalu mengikuti pola **AAA**:

### 1. Arrange (Persiapan)
Siapkan datanya.
Misal: *"Buat satu user dummy di database."*

### 2. Act (Aksi)
Lakukan tindakannya.
Misal: *"User itu mencoba login dengan password yang salah."*

### 3. Assert (Pengecekan)
Pastikan hasilnya sesuai harapan.
Misal: *"Pastikan sistem menolak dan tidak memberikan token."*

### Contoh Bahasa Manusia (Pest PHP)
```php
test('user cannot login with wrong password', function () {
    // Arrange
    $user = User::factory()->create(['password' => bcrypt('rahasia')]);

    // Act
    $response = post('/login', [
        'email' => $user->email,
        'password' => 'salah123'
    ]);

    // Assert
    $response->assertStatus(401); // Harapan: Error 401 Unauthorized
});
```

Simpel kan? Beneran kayak baca bahasa Inggris.
