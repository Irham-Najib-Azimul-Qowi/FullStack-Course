# Tugas Latihan: Menguasai Logika PHP 🏋️‍♂️

Selamat bergabung di dunia backend!
Tugas ini wajib kamu kerjakan di VS Code.
Jangan cuma dibaca. Ketik ulang. Rasakan errornya. Nikmati hasilnya.

---

## 🛠️ Persiapan
1.  Buka XAMPP, Start **Apache**.
2.  Buka folder `C:\xampp\htdocs`.
3.  Buat folder baru dengan nama `latihan-php`.
4.  Buka folder itu di VS Code.

---

## Tugas 1: Hello World Variable 📦
**File**: `satu.php`

Buat kode untuk menampilkan biodata diri pakai variabel.
Wajib ada:
- Nama (String)
- Umur (Integer)
- Saldo Dompet (Float/Double)

**Ekspektasi Output di Browser**:
"Halo, nama saya Budi. Umur saya 20 tahun. Uang saya Rp 50000.5"

---

## Tugas 2: Mesin Kasir Sederhana (Logic) 🏪
**File**: `dua.php`

Buat logika diskon seperti materi, tapi tambahkan aturan baru:
1.  Jika total belanja > 100.000, diskon 10%.
2.  Jika total belanja > 50.000, diskon 5%.
3.  Di bawah itu, tidak ada diskon.

Coba ganti-ganti nilai `$totalBelanja` kamu dan lihat apakah diskonnya berubah.

---

## Tugas 3: Ganjil atau Genap? (Thinking) 🧠
**File**: `tiga.php`

Cari tahu cara menentukan angka Ganjil/Genap di PHP.
*Clue: Gunakan operator Modulus (Sisa Bagi) `%`.*

- Input: `$angka = 5` -> Output: "Ganjil"
- Input: `$angka = 10` -> Output: "Genap"

---

## Tugas 4: Daftar Teman (Array + Loop) 📋
**File**: `empat.php`

1.  Buat Array berisi 5 nama temanmu.
2.  Gunakan `foreach` untuk menyapa mereka satu per satu.

**Output**:
- "Halo Anto"
- "Halo Budi"
- "Halo Caca"
...

---

### 🔥 Tantangan Expert (Opsional)
Gabungkan Tugas 2 dan 4.
Buat Array berisi daftar harga barang: `[10000, 50000, 30000]`.
Gunakan Loop untuk menjumlahkan totalnya.
Lalu Berikan diskon jika totalnya memenuhi syarat.

Kalau kamu bisa ini, kamu sudah siap untuk database!
