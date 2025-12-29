# 05. Contoh Sederhana: Hitung Nilai Sekolah 🏫

Mari kita buat program PHP kecil untuk menentukan kelulusan siswa.
Ini adalah contoh penggabungan **Variable, Integer, If-Else, dan String**.

```php
<?php

// 1. INPUT (Variabel)
$namaSiswa = "Budi";
$nilaiUjian = 75;
$nilaiAbsen = 80;

// 2. PROSES (Hitung Rata-rata)
// Rumus: (Nilai Ujian + Nilai Absen) dibagi 2
$rataRata = ($nilaiUjian + $nilaiAbsen) / 2;

// 3. LOGIKA (Kenaikan Kelas)
// Syarat Lulus: Nilai rata-rata harus di atas 70
$status = ""; // Siapkan variabel kosong

if ($rataRata > 70) {
    $status = "LULUS";
} else {
    $status = "TIDAK LULUS";
}

// 4. OUTPUT (Tampilkan ke Layar)
echo "Nama: " . $namaSiswa . "<br>";
echo "Nilai Akhir: " . $rataRata . "<br>";
echo "Status: " . $status;

?>
```

### Apa yang terjadi di sini?
1.  Komputer menyimpan nama "Budi" dan angka 75 & 80.
2.  Komputer menghitung (75+80)/2 = **77.5**.
3.  Komputer cek: Apakah 77.5 > 70? **YA**.
4.  Maka variabel `$status` diisi teks "LULUS".
5.  Layar menampilkan hasil akhirnya.

Sederhana kan?
Semua aplikasi raksasa (Gojek, Tokopedia) hanyalah tumpukan logika-logika sederhana seperti ini yang disusun jadi ribuan baris.
