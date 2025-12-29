# 02. Apa Itu REST API & JSON? 📡

### API (Application Programming Interface)
Analogi Restoran lagi (karena paling gampang):
- **Pelayan** adalah API.
- Tamu (Frontend) pesan makanan.
- Pelayan meneruskan ke Dapur (Backend).
- Pelayan membawa makanan kembali ke Tamu.

Tamu tidak boleh masuk dapur sendiri. Dapur tidak perlu tahu siapa tamunya.
Komunikasi terjadi lewat Pelayan.

---

### REST (Representational State Transfer)
Ini adalah "SOP" atau Aturan Main si Pelayan tadi.
Agar seluruh dunia sepakat, dibuatlah aturan REST:
1.  **Endpoint**: Alamat URL harus jelas. (Misal `/api/products`).
2.  **HTTP Method**: Jenis perintah harus jelas.
    - `GET`: Minta data (Read).
    - `POST`: Kirim data baru (Create).
    - `PUT`: Update data (Update).
    - `DELETE`: Hapus data (Delete).
3.  **Stateless**: server tidak nyimpen memori sesi user (Setiap request harus bawa tiket/token sendiri).

---

### JSON (JavaScript Object Notation) 📦
Ini adalah "Bahasa" yang dipakai Pelayan.
Bentuknya teks yang sangat ringan.
- Kurung Kurawal `{}` artinya Objek (Satu benda).
- Kurung Siku `[]` artinya Array (Banyak benda).

Contoh JSON Produk:
```json
{
    "id": 1,
    "name": "Laptop Gaming",
    "specs": ["Ram 16GB", "SSD 1TB"],
    "is_active": true
}
```

Semua bahasa pemrograman (PHP, Python, JS, Java, Go) BISA membaca ini.
Inilah bahasa pemersatu bangsa Internet.
