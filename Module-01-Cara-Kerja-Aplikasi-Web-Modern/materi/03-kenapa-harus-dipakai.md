# 03. Kenapa Arsitektur Ini Ada? 🤔

Mungkin kamu bertanya:
*"Kenapa harus ribet dipisah Client dan Server? Kenapa aplikasinya nggak ditaruh di HP user aja semua?"*

Ini pertanyaan bagus. Jawabannya ada 3:

### 1. Centralized Data (Satu Kebenaran) 🎯
Bayangkan kalau data stok barang Nexa Store disimpan di HP masing-masing user.
- HP Budi bilang: Stok Sepatu = 10.
- HP Ani bilang: Stok Sepatu = 8.
- Siapa yang benar??

Dengan adanya **SERVER**, kita punya "Satu Sumber Kebenaran".
- HP Budi tanya ke Server: "Stok berapa?" -> Server: "Sisa 5".
- HP Ani tanya ke Server: "Stok berapa?" -> Server: "Sisa 5".
Semua orang melihat data yang sama, update, dan real-time.

### 2. Security (Keamanan) 🔒
Kode backend itu sifatnya **RAHASIA**.
Di sana ada password database, ada API Key pembayaran bank, ada logika bisnis perusahaan.

Kalau semua kode itu kamu taruh di "Client" (di HP user), maka hacker bisa dengan mudah membuka aplikasinya, melihat kodenya, dan mencuri password database.
Karena kode Frontend (HTML/JS) itu **BISA DIBACA** oleh siapa saja (bisa di-Inspect Element).

Server adalah benteng. Kode di server tidak bisa dilihat oleh penggunanya. Pengguna cuma terima hasil jadi.

### 3. Performance (Beban Kerja) 🚀
Database itu berat. Mengolah ribuan transaksi itu butuh RAM besar.
Kalau semua beban itu ditaruh di HP user, HP mereka akan panas dan lemot.

Biarkan Server (yang speknya super komputer) yang kerja berat.
HP user cukup terima hasil ringan saja.
Ibaratnya: Biarkan Koki yang capek masak di dapur panas. Pelanggan di meja cukup duduk manis terima makanan.
