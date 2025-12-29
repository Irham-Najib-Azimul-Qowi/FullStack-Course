# Tugas Latihan: Speed Demon 😈

Misi ini fokus mengubah "Kode Lambat" jadi "Kode Cepat".

---

## Misi 1: The Seeding (Persiapan Data) 🌱
Kita butuh data banyak biar kerasa bedanya.
1.  Buat `ProductSeeder`.
2.  Isi loop 100 kali.
3.  Simpan 100 produk dummy ke database.

## Misi 2: Pagination Implementation 📄
1.  Ubah `ProductController@index` jadi pakai `paginate(6)`.
2.  Di React `Dashboard.jsx`, tampilkan hanya 6 produk.
3.  Buat tombol "Next Page" dan "Prev Page".
    - Kalau diklik, panggil API `?page=2`.

## Misi 3: The Debugger (N+1 Hunt) 🕵️
1.  Tambahkan relasi: `Product` belongsTo `User` (seller).
2.  Tampilkan nama seller di card produk React.
3.  Di Laravel, pastikan kamu pakai `with('user')`.
4.  Coba hapus `with('user')`, rasakan bedanya (kalau pakai debugbar akan kelihatan query membengkak).

---

## checklist Keberhasilan ✅
- [ ] Saya paham bahayanya N+1 Problem.
- [ ] Saya selalu pakai `with()` kalau butuh data relasi.
- [ ] API saya mereturn data dalam bentuk Pagination object.
- [ ] Frontend saya bisa menghandle "Next Page".

Performa adalah fitur yang tak terlihat, tapi paling dirasakan user.
Keep it fast! ⚡
