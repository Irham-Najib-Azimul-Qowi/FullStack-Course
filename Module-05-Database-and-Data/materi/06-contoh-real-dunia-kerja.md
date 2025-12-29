# 06. Contoh Real Dunia Kerja: Skema Produk Nexa Store 🏬

Di Nexa Store, tabel produk kita tidak sesederhana contoh tadi.
Kita harus memikirkan kebutuhan bisnis.

### Analisa Kebutuhan Bisnis
HRD bertanya: *"Mas, tolong desain tabel produk dong."*
Kamu harus tanya balik:
1.  "Barangnya punya kategori nggak?" -> Punya.
2.  "Harganya bisa desimal nggak?" -> Bisa.
3.  "Gambarnya bisa banyak atau satu?" -> Satu dulu aja.

### Hasil Desain (Migration)

```php
Schema::create('products', function (Blueprint $table) {
    $table->id();
    
    // Informasi Dasar
    $table->string('name');
    $table->string('slug')->unique(); // URL cantik (misal: sepatu-nike), tidak boleh kembar
    
    // Data Jualan
    $table->decimal('price', 10, 2); // Harga Desimal (10 digit, 2 koma)
    $table->integer('stock')->unsigned(); // Stok gak boleh minus (Unsigned)
    
    // Kategorisasi (Relasi nanti)
    $table->string('category')->nullable(); // Boleh kosong dulu
    
    // Status
    $table->boolean('is_active')->default(true); // Defaultnya barang aktif dijual
    
    $table->timestamps();
});
```

### Analisa Profesional ✨
1.  **`unique()`**: Menjaga agar tidak ada URL produk yang kembar.
2.  **`decimal`**: Lebih presisi daripada integer untuk uang (menghindari error pembulatan).
3.  **`unsigned()`**: Menjaga data valid. Masa stok -5? Tidak masuk akal.
4.  **`nullable()`**: Antisipasi kalau user lupa isi kategori, tidak error.

Inilah bedanya codingan Junior vs Senior.
Senior memikirkan validasi data SEJAK DARI LEVEL DATABASE.
