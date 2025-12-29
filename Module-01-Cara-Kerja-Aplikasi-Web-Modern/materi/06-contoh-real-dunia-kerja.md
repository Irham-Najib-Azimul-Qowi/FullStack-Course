# 06. Contoh Real Dunia Kerja: Checkout Tokopedia/Shopee 🛒

Sekarang kita pakai contoh serius.
Apa yang terjadi secara teknis saat kamu menekan tombol **"BELI"** di aplikasi e-commerce?

Ini yang terjadi di balik layar dalam hitungan 0.5 detik:

### 1. Client (Aplikasi HP)
User klik "Beli".
Aplikasi mengirim data JSON ke Server:
```json
{
  "product_id": 99,
  "qty": 1,
  "user_id": 555,
  "token": "rahasia-xyz"
}
```

### 2. Guard (Security Check) 👮
Server menerima data.
- Cek Token: "Apakah ini benar user asli atau hacker?"
- Cek User ID: "Apakah akun ini tidak di-banned?"

### 3. Backend Logic (Inventory Check) 📦
Server bertanya ke Database:
*"Halo DB, Product #99 stoknya masih ada nggak?"*

### 4. Database Response
- DB Jawab: *"Ada bos, sisa 1."*

### 5. Backend Action (Locking) 🔒
Karena sisa 1 dan ada yang mau beli, Server harus **MENGUNCI** stok itu.
Supaya kalau ada orang lain klik beli di detik yang sama, dia nggak kebagian.
Server mengurangi stok: `Stock = Stock - 1`.

### 6. Payment Logic 💳
Server menghitung harga: Harga Barang + Ongkir - Diskon.
Total = Rp 150.000.

### 7. Server Response
Server mengirim balasan ke Aplikasi HP:
```json
{
  "status": "success",
  "message": "Order Created",
  "payment_total": 150000,
  "order_id": "INV/2024/001"
}
```

### 8. Client Display
Aplikasi HP menerima balasan sukses.
Layar HP berubah dari Halaman Produk -> Halaman Pembayaran.
Muncul tulisan: *"Silakan bayar Rp 150.000 ke rekening BCA..."*

---

Lihat?
Klik simpel itu memicu serangkaian percakapan rumit.
Sebagai Full Stack Developer, kamu yang merancang **SEMUA** percakapan itu.
Kamu yang bikin tombolnya (Frontend), dan kamu yang bikin logika penguranan stoknya (Backend).
