# Tugas Latihan: Eloquent Playground 🎰

Di modul ini, kita akan mengubah aplikasi "Static" kita menjadi "Dynamic".
Semua data harus diambil dari Database.

---

## Misi 1: Setup Model Student 🎓
Di Modul 5, kamu membuat tabel `students`. Sekarang buat Model-nya.
1.  Terminal: `php artisan make:model Student`.
2.  Buka `app/Models/Student.php`. Tambahkan `protected $fillable = ['name', 'email', 'birth_date', 'pocket_money'];`.
3.  Buka **Tinker** (Playground Terminal) untuk isi data:
    - Ketik: `php artisan tinker`.
    - Ketik: `App\Models\Student::create(['name'=>'Budi', 'email'=>'budi@sekolah.com', 'birth_date'=>'2005-01-01', 'pocket_money'=>5000]);`
    - Ketik: `exit`.

## Misi 2: StudentController (Read) 📖
1.  Buat/Edit `StudentController`.
2.  Di function `index`, ambil semua siswa: `$students = Student::all();`.
3.  Kirim ke View `students.index`.
4.  Tampilkan di tabel HTML.

## Misi 3: Nexa Store Real Data (Product) 🏬
1.  Pastikan Model `Product` sudah punya property `$fillable` (name, price, stock, description).
2.  Isi data produk minimal 3 via PHPMyAdmin atau Tinker.
3.  Edit `ProductController` agar mengambil data asli (`Product::all()`).
4.  Di halaman `/products`, pastikan yang muncul adalah data yang barusan kamu input.

## Misi 4: Fitur "Out of Stock" (Filter) 🕵️
Buat Route baru `/products/empty`.
Tugas: Tampilkan hanya produk yang `stock`-nya 0 (Habis).
Clue: Gunakan `Product::where(...)->get()`.

---

## checklist Keberhasilan ✅
- [ ] Saya bisa mengisi data ke database lewat Tinker atau Controller (Create).
- [ ] Halaman `/products` menampilkan data yang sesuai dengan isi PHPMyAdmin (Read).
- [ ] Saya paham kenapa harus pakai `$fillable`.

Jika semua centang hijau, lanjut ke Modul 7.
Gudang kita sudah siap. Sekarang saatnya kita membuka "Pintu Belakang" (API) untuk aplikasi HP!
