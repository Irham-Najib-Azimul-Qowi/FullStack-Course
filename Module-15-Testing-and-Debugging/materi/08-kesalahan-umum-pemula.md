# 08. Kesalahan Umum Pemula ⚠️

### 1. Test Pakai Database Asli (Bahaya!) 🧨
Jangan pernah jalankan test fitur (yang ada insert/delete) di database produksi.
Data asli bisa hilang!
**Solusi**:
- Setup file `.env.testing`.
- Gunakan database terpisah (misal: `nexastore_testing`) atau SQLite in-memory (`:memory:`).
- Laravel otomatis pakai `.env.testing` kalau dijalankan lewat `php artisan test`.

### 2. Assert Cuma Status Code (Kurang Teliti)
Cuma cek `$response->assertStatus(200)` itu belum cukup.
Bisa jadi statusnya 200, tapi isinya array kosong, atau pesan error yang terbungkus 200.
**Solusi**: Cek juga isinya. `assertJson(['created' => true])`.

### 3. Lupa `RefreshDatabase`
Kalau test pertama bikin user `test@mail.com`.
Test kedua bikin user `test@mail.com` lagi.
Error: *Integrity constraint violation (Duplicate entry)*.
**Solusi**: Selalu pakai `use RefreshDatabase;` agar setiap test mulai dari nol (database bersih).

### 4. `dd()` Ketinggalan
Sering banget debugging pakai `dd($variabel)`, terus lupa dihapus.
Pas di-deploy, user dapet layar putih isi variabel dump.
**Solusi**: Pakai Testing! Test akan error kalau outputnya gak sesuai JSON yang diharapkan (karena ada sampah dump).
