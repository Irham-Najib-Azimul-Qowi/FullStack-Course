# 04. Bagaimana Cara Kerjanya? (Function & Loop) 🔄

Selain menyimpan data (Variabel) dan mikir (If), PHP punya dua kekuatan super lain:
1.  **Function**: Membungkus rumus biar bisa dipakai ulang.
2.  **Looping**: Melakukan hal yang sama 1000x tanpa capek.

---

## 1. Function (Mesin Pencetak) 🏭

Bayangkan kamu punya rumus diskon yang rumit: `(Harga * Diskon) + Pajak - Cashback`.
Kalau kamu punya 50 produk, masa kamu tulis rumus itu 50 kali? Capek.

Solusinya: Bungkus rumus itu dalam **FUNCTION**.

```php
function hitungHargaAkhir($harga) {
    $diskon = 10000;
    $pajak = 2000;
    return $harga - $diskon + $pajak;
}
```

Sekarang, mau hitung harga sepatu? `hitungHargaAkhir(200000)`.
Mau hitung harga tas? `hitungHargaAkhir(500000)`.
Cukup panggil namanya, mesinnya jalan sendiri. Coding jadi rapi dan hemat baris.

---

## 2. Looping (Robot Pengulang) 🤖

Bayangkan Nexa Store punya 1000 produk.
Kamu mau menampilkan nama produk itu di layar.
Apakah kamu akan ketik `echo $produk1`, `echo $produk2`, sampai 1000x? Jari keriting.

Pakailah **FOREACH** (Untuk setiap...)

```php
$semuaProduk = ['Sepatu', 'Tas', 'Topi', 'Baju']; // Ini Array (Daftar)

foreach ($semuaProduk as $barang) {
    echo "Saya menjual " . $barang . "<br>";
}
```

Komputer akan otomatis berputar:
- Putaran 1: $barang = 'Sepatu'. Cetak.
- Putaran 2: $barang = 'Tas'. Cetak.
- ... sampai habis.

Mau produknya ada sejuta pun, kodenya tetap cuma 3 baris di atas. Sakti kan?
Itulah kenapa programmer itu "Pemalas yang Pintar". Kita malas ngetik ulang, jadi kita suruh komputer yang ulang.
