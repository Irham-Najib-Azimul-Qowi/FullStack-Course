# 02. Apa Itu ORM (Eloquent)? 📖

### ORM = Object Relational Mapping
Singkatnya: **Penerjemah**.

- **Bahasa Kita**: PHP (Object).
- **Bahasa Database**: SQL (Relational).

Mereka berdua itu beda alam. Susah ngobrol.
ORM adalah "Kamus Berjalan" yang ada di tengah-tengah.

### Konsep: 1 Tabel = 1 Model
Ini aturan emasnya.
Jika kamu punya Tabel di Database, kamu WAJIB punya Model di Laravel.

| Database Table | Laravel Model | Lokasi File |
| :--- | :--- | :--- |
| `products` (Plural) | `Product` (Singular) | `app/Models/Product.php` |
| `users` (Plural) | `User` (Singular) | `app/Models/User.php` |
| `transactions` | `Transaction` | `app/Models/Transaction.php` |

### Kenapa Namanya Singular (Tunggal)?
Karena Class `Product` itu mewakili **Satu Barang**.
Kalau tabel `products`, itu mewakili **Gudang**.

Jadi saat kita coding:
`$sepatu = new Product();`
Artinya kita sedang membuat **Satu Objek Produk Baru** di memori PHP.
Nanti saat kita suruh simpan, Eloquent akan melemparnya ke tabel `products`.

Sangat logis, kan?
