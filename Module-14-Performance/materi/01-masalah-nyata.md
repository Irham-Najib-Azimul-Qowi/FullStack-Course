# 01. Cerita Masalah Nyata 😫

## Kasus: Daftar Transaksi

Bayangkan kamu punya halaman "History Belanja".
Kamu menampilkan 100 transaksi terakhir.
Setiap transaksi, kamu mau menampilkan **Nama User** pembelinya.

### Kode Polos (Lazy Loading):
```php
$transactions = Transaction::all(); // Ambil 100 transaksi

foreach($transactions as $t) {
    echo $t->user->name; // Ambil User pemilik transaksi
}
```

### Apa yang terjadi di belakang layar?
1.  **Query 1**: `SELECT * FROM transactions` (Dapat 100 baris).
2.  **Looping 1**: `SELECT * FROM users WHERE id = ...`
3.  **Looping 2**: `SELECT * FROM users WHERE id = ...`
4.  ...
5.  **Looping 100**: `SELECT * FROM users WHERE id = ...`

Total Query: **1 + 100 = 101 Query**.
Ini disebut **N+1 Problem**.
Kalau ada 1000 transaksi, berarti 1001 query.
Database akan teriak ampun-ampunan. Website jadi super lemot.

Banyak Junior Developer tidak sadar hal ini karena di localhost datanya cuma sedikit (cepat).
Begitu deploy ke production dengan ribuan data, website langsung **Mogok**.

---

## Solusi: Eager Loading (Angkut Sekalian) 🚛

Gimana kalau kita bilang ke Laravel:
*"Eh tolong ambilin 100 Transaksi, DAN SEKALIAN ambilin User-nya ya."*

```php
$transactions = Transaction::with('user')->get();
```

Hasilnya cuma **2 Query**:
1.  `SELECT * FROM transactions`
2.  `SELECT * FROM users WHERE id IN (1, 2, 3, ... 100)`

Dari 101 Query jadi 2 Query.
Kecepatan naik 50x lipat.
