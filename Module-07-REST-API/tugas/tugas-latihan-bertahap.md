# Tugas Latihan: Mengoperasikan Postman 🚀

Di modul ini, 80% waktumu akan habis di Postman (atau Thunder Client).
Lupakan Browser sejenak.

---

## Misi 1: Hello API 👋
1.  Buka `routes/api.php`.
2.  Buat Route `/biodata` (GET).
3.  Return JSON berisi: Nama, Umur, dan Hobi kamu.
4.  Buka Postman -> `GET http://localhost:8000/api/biodata`.
5.  Pastikan muncul JSON yang benar.

## Misi 2: Controller API 🎮
1.  Gunakan `ProductController` yang sudah kamu buat di Materi 07.
2.  Tambah Method `show($id)`.
    - Logic: `return response()->json(Product::find($id));`
    - Route: `Route::get('/products/{id}', ...)`
3.  Tes di Postman: `GET .../api/products/1`.
    - Harus muncul 1 barang saja.

## Misi 3: The Creator (POST Request) 📮
Ini tantangan sesungguhnya.
1.  Tambah Method `store(Request $request)` di Controller.
    - Logic: `$p = Product::create($request->all()); return response()->json($p);`
    - Jangan lupa `$fillable` di Model sudah aman.
2.  Tes di Postman:
    - Method: **POST**.
    - URL: `.../api/products`.
    - **Body**: Pilih **Raw** -> **JSON**.
    - Isi: `{"name": "Mouse Gaming", "price": 150000, "stock": 5}`.
    - Klik Send.
3.  Cek di Database (PHPMyAdmin). Apakah "Mouse Gaming" masuk?

## Checklist Keberhasilan
- [ ] Bisa GET data JSON.
- [ ] Bisa POST data JSON (Masuk ke DB).
- [ ] Paham cara pakai Header `Accept: application/json`.

Jika kamu berhasil POST via Postman, selamat!
Kamu sudah melakukan apa yang dilakukan aplikasi Android/iOS saat "Tambah Barang".
