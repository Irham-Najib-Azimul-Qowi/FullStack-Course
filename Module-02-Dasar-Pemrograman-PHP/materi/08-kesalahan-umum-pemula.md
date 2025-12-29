# 08. Kesalahan Umum Pemula ⚠️

PHP itu bahasa yang "pemaaf", tapi kalau salah syntax, dia akan galak (Error 500).

### 1. Lupa Titik Koma (;) 😡
Ini musuh bebuyutan sejuta umat.
Di PHP, setiap baris perintah WAJIB ditutup dengan `;`.
```php
$nama = "Budi"  // ERROR!
echo $nama;
```
*Solusi:* Cek baris sebelum error message. Biasanya titik komanya kurang di sana.

### 2. Sama Dengan (=) vs Banding (==) 🤔
Ini fatal.
- `$a = 5` artinya **MENGISI** variabel a dengan angka 5.
- `$a == 5` artinya **MENGECEK** apakah a isinya 5?

Jangan pakai `=` di dalam IF.
```php
if ($total = 0) { ... } // INI SALAH! Ini akan selalu bernilai False/0.
if ($total == 0) { ... } // INI BENAR.
```

### 3. Infinite Loop (Looping Selamanya) ♾️
Hati-hati saat pakai `while`. Kalau kondisinya lupa diupdate, komputer akan hang.
```php
$i = 1;
while ($i < 10) {
    echo "Halo";
    // Lupa nulis $i++ (ditambah 1)
}
```
Kode di atas akan mencetak "Halo" milyaran kali sampai laptopmu meledak (hang).

### 4. Case Sensitive (Huruf Besar Kecil)
- Variabel `$Nama` BEDA dengan `$nama`.
- Tapi Fungsi `echo` SAMA dengan `ECHO`.
Saran: **Gunakan huruf kecil semua untuk variabel** biar aman. `$nama_users`.
