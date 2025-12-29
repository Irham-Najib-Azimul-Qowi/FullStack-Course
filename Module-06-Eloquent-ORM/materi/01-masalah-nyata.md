# 01. Cerita Masalah Nyata 😫

## Horor Bernama "SQL Injection" 💉

Bayangkan kamu membuat fitur Login pakai cara lama (SQL Manual).
Kodenya kira-kira begini:
`SELECT * FROM users WHERE email = '$emailInput'`;

### Serangan Hacker
Si Hacker memasukkan email aneh: `' OR '1'='1`.
Jadinya database membaca:
`SELECT * FROM users WHERE email = '' OR '1'='1'`;

Karena `1=1` itu SELALU BENAR (True), maka database langsung mempersilakan Hacker masuk **TANPA PASSWORD**.
Ini disebut **SQL Injection**.
Dulu, jutaan website bobol gara-gara kebodohan ini.

### Masalah Lain: Capek Ngetik
Kamu mau ambil data user, produk, transaksi.
Kamu harus nulis `SELECT * FROM...` berulang-ulang ratusan kali.
Capek. Membosankan. Rawan Typo.

---

## Solusi: Eloquent ORM 🛡️

Laravel datang dengan Eloquent.
Dia bilang: *"Jangan tulis SQL manual. Biar aku yang tuliskan buat kamu."*

Saat kamu tulis:
`User::where('email', $emailInput)->first();`

Eloquent (di belakang layar) akan:
1.  Membersihkan `$emailInput` dari karakter jahat hacker.
2.  Menuliskan SQL yang aman dan efisien.
3.  Mengirimkan hasilnya ke kamu.

Jadi coder Laravel itu **Otomatis Aman** dari SQL Injection dasar.
Dan kodinganmu jadi pendek, rapi, dan cantik.
