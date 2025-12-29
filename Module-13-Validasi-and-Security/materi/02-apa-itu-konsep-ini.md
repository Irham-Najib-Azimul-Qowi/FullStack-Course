# 02. Apa Itu Validasi & Sanitasi? 🧹

### 1. Validasi (Pemeriksaan)
Ini proses ngecek: "Apakah datanya sesuai aturan?"
Laravel punya segudang aturan (`rules`):
- `required`: Wajib isi.
- `email`: Harus format email.
- `numeric`: Harus angka.
- `min:8`: Minimal 8 karakter.
- `unique:users`: Gak boleh kembar sama data di tabel users.

### 2. Form Request (Tempat Spesial)
Jangan nulis validasi di Controller! Itu bikin Controller gendut dan kotor.
Laravel menyediakan tempat khusus bernama **Form Request**.
Class terpisah yang fungsinya CUMA buat validasi.

```php
// Daripada di Controller:
$request->validate([...]);

// Mending bikin file terpisah:
php artisan make:request StoreProductRequest
```
Ini membuat kode lebih rapi (Clean Code).

### 3. Sanitasi (Pembersihan)
Ini proses membersihkan data dari kuman.
Contoh: User input nama `<b>Budi</b>`.
Kita simpan sebagai `Budi` saja (tag `<b>` dibuang).
Laravel otomatis melakukan sanitasi dasar, tapi kita harus waspada.
