# 02. Apa Itu Database & Migration? 🏗️

### Database = Excel Raksasa 📊
Jangan pusing dengan istilah SQL. Bayangkan saja Excel.

1.  **Database** = Satu File Excel (misal: `nexastore.xlsx`).
2.  **Table** = Sheet di dalamnya (sheet `Produk`, sheet `User`).
3.  **Column** = Judul Header (Nama, Harga, Stok).
4.  **Row** = Baris datanya.

Bedanya, Database diproses oleh mesin (MySQL), bukan dibuka pakai mouse.
Dia bisa menampung JUTAAN baris data tanpa nge-lag.

---

### Apa Itu Migration? (Cetak Biru) 📐

Migration adalah **Gambar Arsitek** (Blueprint).
Sebelum tukang bangunan (MySQL) membangun tembok, dia butuh gambar kerjanya.

Di Laravel, Migration itu file PHP biasa tapi sakti.

**Contoh Bahasa Manusia:**
"Buat tabel namanya `products`. Isinya kolom `id` (angka), `name` (teks), dan `price` (angka)."

**Contoh Bahasa Migration:**
```php
Schema::create('products', function (Blueprint $table) {
    $table->id();
    $table->string('name');
    $table->integer('price');
});
```

### Kenapa Disebut "Migration"?
Seperti burung yang bermigrasi, database kita juga bisa **Maju** dan **Mundur**.
- `php artisan migrate` (Maju): Membangun tabel baru.
- `php artisan migrate:rollback` (Mundur): Menghancurkan tabel (kalau salah buat).

Sifat "Bisa Undo" inilah yang membuat programmer berani bereksperimen.
Salah bikin tabel? Rollback aja. Beres.
