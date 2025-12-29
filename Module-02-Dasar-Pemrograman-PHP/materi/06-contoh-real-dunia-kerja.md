# 06. Contoh Real Dunia Kerja: Hitung Invoice Toko 🧾

Di dunia kerja, kamu jarang disuruh hitung nilai sekolah.
Kamu disuruh hitung **DUIT**.

Ini contoh skrip PHP backend untuk menghitung Total Belanja di Nexa Store.

```php
<?php

// --- DATA DARI DATABASE (Ceritanya) ---
$carts = [
    ['nama' => 'Sepatu Nike', 'harga' => 500000, 'qty' => 1],
    ['nama' => 'Kaos Kaki',   'harga' => 25000,  'qty' => 2]
];

$userMember = "GOLD"; // Member Gold dapat diskon
$ongkir = 20000;

// --- PROSES BELAKANG LAYAR ---

$subtotal = 0;

// 1. Looping hitung total barang
foreach ($carts as $item) {
    $totalPerItem = $item['harga'] * $item['qty'];
    $subtotal = $subtotal + $totalPerItem;
}
// Skrg subtotal = 500.000 + (25.000*2) = 550.000

// 2. Cek Diskon Member
$diskon = 0;
if ($userMember == "GOLD") {
    $diskon = 0.1 * $subtotal; // Diskon 10%
} elseif ($userMember == "SILVER") {
    $diskon = 0.05 * $subtotal; // Diskon 5%
}

// 3. Hitung Grand Total
$grandTotal = ($subtotal - $diskon) + $ongkir;

// --- RESPONSE JSON (Dikirim ke Frontend) ---
// Kita format jadi uang Rupiah biar cantik
echo "Subtotal: Rp " . number_format($subtotal) . "<br>";
echo "Diskon: Rp " . number_format($diskon) . "<br>";
echo "Ongkir: Rp " . number_format($ongkir) . "<br>";
echo "-------------------------- <br>";
echo "TOTAL BAYAR: Rp " . number_format($grandTotal);

?>
```

### Bedanya dengan Contoh Sederhana
1.  **Array Multidimensi**: Data belanjaan (`$carts`) lebih kompleks, mirip database asli.
2.  **Multilevel If**: Ada if, elseif (Gold, Silver).
3.  **Formatting**: Menggunakan fungsi bawaan PHP `number_format` agar angka 500000 jadi 500,000.

Inilah kode yang berjalan setiap kali kamu melihat "Total Keranjang Belanja" di toko online.
