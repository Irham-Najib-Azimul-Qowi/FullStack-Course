# Tugas Latihan: React Dojo 🥋

Saatnya melatih otot React kamu.
Kerjakan ini di dalam project `nexa-frontend` yang sudah kamu buat.

---

## Misi 1: Kartu Nama (Props) 📇
1.  Buat komponen baru `src/components/ProfileCard.jsx`.
2.  Komponen ini harus menerima props: `nama`, `job`, `kota`.
3.  Tampilkan dalam kotak (div) dengan border.
4.  Di `App.jsx`, panggil komponen ini 3 kali dengan data berbeda (misal: Budi, Ani, Siti).

## Misi 2: Tombol Like (State) 👍
1.  Buat komponen `LikeButton.jsx`.
2.  Pakai `useState` untuk menyimpan jumlah like (mulai dari 0).
3.  Tampilkan tombol: "Like (0)".
4.  Kalau diklik, angkanya nambah jadi "Like (1)".
5.  Bonus: Kalau angka genap, warna tombolnya biru. Kalau ganjil, merah.

## Misi 3: The Toggle (Conditional Rendering) 💡
1.  Buat tombol "Sembunyikan / Tampilkan".
2.  Kalau diklik, sebuah paragraf teks hilang.
3.  Kalau diklik lagi, paragrafnya muncul.
4.  Clue: `const [visible, setVisible] = useState(true)`. Gunakan `{visible && <p>...</p>}`.

---

## Checklist Keberhasilan ✅
- [ ] Saya paham cara bikin file `.jsx` baru dan meng-import-nya.
- [ ] Saya bisa mengirim data dari Induk ke Anak (Props).
- [ ] Saya bisa membuat halaman berubah saat tombol diklik (State).

Jika kamu berhasil, selamat! Kamu sudah resmi meninggalkan dunia HTML Statis.
Website kamu sekarang "hidup".
