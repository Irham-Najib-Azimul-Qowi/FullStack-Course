# 07. Kaitan dengan Project: Mengunci Nexa Store 🔒

Hingga Modul 7, API Produk kita terbuka lebar.
Sekarang kita gembok.

### Misi Hari Ini: "Security Implementation"

1.  **Register & Login**:
    Kita butuh user Admin untuk masuk.
    - Karena kita belum bikin UI Register, kita pakai **Tinker** atau **Seeder** saja untuk bikin user admin pertama.
    - Buat `UserSeeder`. Bikin user: `admin@nexastore.com`, password: `password`.

2.  **AuthController**:
    Implementasikan kode login dari Materi 05 di project `nexa-store`.

3.  **Route Protection**:
    Di `routes/api.php`:
    - `GET /products` -> Biarkan Public (Customer boleh lihat barang).
    - `POST /products` -> Masukkan ke Middleware Auth (Cuma admin yang boleh nambah barang).
    - `DELETE /products` -> Masukkan ke Middleware (Bahaya!).

### Simulasi Hack
- Coba request DELETE ke `/api/products/1` tanpa token.
- Harusnya Gagal (401).
- Coba Login, dapat Token.
- Copy Token, masukkan ke Header Postman.
- Coba DELETE lagi.
- Harusnya Sukses (200).

Rasakan sensasi menjadi "Yang Berhak".
