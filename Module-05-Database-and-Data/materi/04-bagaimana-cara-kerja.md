# 04. Bagaimana Cara Kerjanya? (The Workflow) ⚙️

Ini adalah rutinitas seorang Backend Developer setiap hari. Hafalkan alurnya.

### Langkah 1: Panggil Arsitek (Make Migration)
Kita suruh Artisan buatkan file biru cetak baru.
`php artisan make:migration create_products_table`

Artisan akan membuat file di folder `database/migrations`.
Nama filenya ada tanggalnya: `2024_12_29_000000_create_products_table.php`.

### Langkah 2: Gambar Denah (Edit Migration)
Buka file itu. Di dalam function `up()`:

```php
public function up()
{
    Schema::create('products', function (Blueprint $table) {
        $table->id(); // Kolom ID Otomatis
        $table->string('name'); // Kolom Nama (Teks pendek)
        $table->text('description'); // Kolom Deskripsi (Teks panjang)
        $table->integer('price'); // Kolom Harga (Angka)
        $table->integer('stock')->default(0); // Kolom Stok (Default 0)
        $table->timestamps(); // Kolom created_at & updated_at
    });
}
```

### Langkah 3: Bangun Gedung (Run Migrate)
Jalankan perintah sakti:
`php artisan migrate`

Laravel akan konek ke MySQL, dan mengubah kode PHP di atas menjadi tabel asli.
**Output:** `Migration table created successfully.`

---

### Fitur Tambahan: Seeder (Tukang Isi Data) 🌱
Setelah tabel jadi, masa kosong? Kita butuh data contoh.
Daripada input manual, kita pakai **Seeder**.

1.  Buat Seeder: `php artisan make:seeder ProductSeeder`
2.  Isi datanya di file `database/seeders/ProductSeeder.php`.
3.  Jalankan: `php artisan db:seed`.

Hasilnya: Tabelmu langsung penuh dengan data contoh. Siap dipakai buat testing.
