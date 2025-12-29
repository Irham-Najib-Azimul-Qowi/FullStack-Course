# 05. Contoh Sederhana: Unit Testing 🌡️

Kita tes fungsi sederhana dulu. Tanpa database.

### Kasus: Helper Format Rupiah
Misal kita punya fungsi `format_rupiah($angka)`.
Kita tes apakah dia menghasilkan string yang benar.

### 1. Buat Test File
`php artisan pest:test FormatRupiahTest --unit`

### 2. Tulis Test (`tests/Unit/FormatRupiahTest.php`)

```php
test('it formats number to rupiah', function () {
    // Arrange
    $angka = 50000;

    // Act
    $hasil = "Rp " . number_format($angka, 0, ',', '.'); 
    // (Anggaplah ini logika fungsi kita)

    // Assert
    expect($hasil)->toBe('Rp 50.000');
});
```

### 3. Jalankan Test
Buka terminal:
`php artisan test`

Hasilnya:
`PASS Tests\Unit\FormatRupiahTest`
`✓ it formats number to rupiah`

Hijau = Bahagia.
