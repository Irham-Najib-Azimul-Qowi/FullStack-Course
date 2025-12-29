# 04. Bagaimana Cara Kerjanya? (The Cycle) 🔄

Ini adalah inti dari segala inti web development.
Hafalkan alur ini di luar kepala.

Namanya adalah: **REQUEST - RESPONSE CYCLE**.

---

### Langkah 1: The Request (Permintaan) ✉️
Browser (Client) mengirim surat ke Server.
Surat ini isinya bukan cuma "Minta Web Dong", tapi detail:
- **URL**: Alamat tujuan (misal: `nexastore.com/produk`)
- **Method**: Mau ngapain?
    - `GET`: "Saya mau ambil data" (Lihat produk)
    - `POST`: "Saya mau kirim data" (Login, beli barang)
    - `PUT`: "Saya mau update data" (Ganti profil)
    - `DELETE`: "Saya mau hapus data"
- **Data**: Isinya apa? (Misal: UserID = 10)

### Langkah 2: Processing (Berpikir) ⚙️
Server menerima surat itu.
Dia tidak langsung kasih jawaban. Dia mikir dulu (pake PHP/Laravel):
1.  **Routing**: "Oh, dia minta alamat `/produk`."
2.  **Controller**: "Oke, panggil bagian gudang."
3.  **Database Query**: "Hei Database, keluarkan semua daftar sepatu!"
4.  **Logic**: "Eh tunggu, diskon lagi 50% ya buat member."

### Langkah 3: The Response (Jawaban) 📦
Server mengirim balasan kembali ke Browser.
Isinya juga detail:
- **Status Code**: Kode rahasia hasil kerja.
    - `200 OK`: "Sukses bos!"
    - `404 Not Found`: "Barangnya nggak ada."
    - `500 Server Error`: "Waduh, dapur kebakaran (error di kode)."
- **Body**: Isinya apa? (Bisa HTML tampilan, atau data JSON murni).

### Langkah 4: Rendering (Menampilkan) 🎨
Browser menerima paket itu.
Browser membaca kode HTML/CSS/JS yang dikirim server, lalu "menggambarnya" di layar HP kamu sehingga jadi tampilan cantik.

---

### 🔥 Kunci Penting!
Siklus ini terjadi SANGAT CEPAT. Hitungan milidetik.
Tapi sebagai developer, kita harus sadar bahwa **ada jeda** di sana.
Itulah kenapa kadang kamu lihat *Loading Spinner* (muter-muter).
Itu artinya: **Browser sudah Request, tapi Server belum kirim Response.**
