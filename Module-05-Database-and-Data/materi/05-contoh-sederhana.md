# 05. Contoh Sederhana: Tabel Berita 📰

Mari kita latihan membuat tabel untuk Portal Berita sederhana.
Kita butuh tabel bernama `news`.

### 1. Perintah Terminal
`php artisan make:migration create_news_table`

### 2. Isi File Migration
Buka `database/migrations/xxxx_create_news_table.php`.

```php
public function up()
{
    Schema::create('news', function (Blueprint $table) {
        $table->id();
        $table->string('title'); // Judul Berita
        $table->string('author'); // Penulis
        $table->text('content'); // Isi Berita
        $table->boolean('is_published')->default(false); // Status Tayang
        $table->timestamps();
    });
}
```

### 3. Eksekusi
`php artisan migrate`

### 4. Cek Hasil (Bukti)
Buka PHPMyAdmin (`localhost/phpmyadmin`).
Buka database `nexa_store` (atau nama db kamu).
Lihatlah, ada tabel baru bernama `news`.
Lihat strukturnya. Sama persis dengan kodinganmu kan?

Selamat, kamu sudah menjadi Arsitek Database! 👷‍♂️
