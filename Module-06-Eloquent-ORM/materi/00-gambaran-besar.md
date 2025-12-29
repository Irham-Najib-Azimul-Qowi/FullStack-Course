# 00. Gambaran Besar: Juru Bicara Database (Eloquent) 🗣️

## Selamat Tinggal SQL Rumit

Di Modul 5, kita sudah membangun Gudang (Database).
Pertanyaannya: **Gimana cara ngambil barang dari gudang itu?**

Cara Lama (SQL Manual):
`SELECT * FROM products WHERE price > 5000 AND category = 'shoes';`
Bahasa ini kaku, beda dengan PHP, dan rawan salah ketik.

Cara Baru (Eloquent ORM):
`Product::where('price', '>', 5000)->where('category', 'shoes')->get();`
Lihat? Bahasanya PHP banget. Enak dibaca seperti bahasa Inggris.

### 🎯 Tujuan Modul Ini
Setelah modul ini, kamu akan:
1.  Bisa menyuruh Database melakukan apa saja TANPA menyentuh kode SQL.
2.  Paham konsep **Model** sebagai wakil dari Tabel.
3.  Menguasai jurus CRUD (Create, Read, Update, Delete) pakai Eloquent.

### 🧩 Apa yang Akan Kita Pelajari?
- **01. Masalah Nyata**: SQL Injection & Spaghetti Code.
- **02. Apa Itu ORM**: Penerjemah bahasa Manusia ke Robot.
- **03. The Model**: File PHP sakti yang mewakili tabel.
- **04. CRUD Sederhana**: Simpan, Baca, Ubah, Hapus.
- **05. Mass Assignment**: Cara input data cepat (tapi bahaya kalau lalai).

Siap memerintah database dengan gaya bos?
Mari panggil Eloquent!
