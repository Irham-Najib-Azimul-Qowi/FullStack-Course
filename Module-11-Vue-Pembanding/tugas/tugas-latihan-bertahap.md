# Tugas Latihan: Vue Playground 🎪

Kita tidak membuat project baru di sini.
Cukup satu file HTML di folder `public/test-vue.html`.
Ketik semua kodemu di file itu.

---

## Misi 1: The Magic Input (v-model) ✍️
1.  Buat input text: `<input v-model="pesan">`.
2.  Di bawahnya, buat teks: `<p>Isi Pesan: {{ pesan }}</p>`.
3.  Cobalah mengetik.
    - Apakah teks di bawahnya ikut berubah real-time?
    - Tanpa `onChange`? Tanpa `useState`? Ajaib kan?

## Misi 2: Toggle Visibility (v-if) 👻
1.  Buat tombol "Cilukba".
2.  Buat gambar atau teks.
3.  Kalau tombol diklik (`@click`), gambar hilang.
4.  Klik lagi, muncul.
    - Clue: `show = !show`.

## Misi 3: List Produk (v-for) 📋
1.  Gunakan data API Nexa Store (`/api/products`).
2.  Fetch data itu saat aplikasi mulai (`ambilData()`).
3.  Tampilkan dalam list `<ul>`.
    - Loop pakai `v-for`.
    - Tampilkan Nama dan Harga.

---

## checklist Keberhasilan ✅
- [ ] Saya bisa merasakan betapa **RINGKASNYA** Vue dibanding React.
- [ ] Saya paham kenapa programmer PHP suka Vue (mirip HTML biasa).
- [ ] Saya bisa mengambil data API dan menampilkannya pakai Vue CDN.

Sekarang kamu punya 2 senjata:
1.  **React**: Untuk project raksasa/internasional.
2.  **Vue**: Untuk project sat-set atau project Laravel monolitik.
Gunakan dengan bijak! 🧙‍♂️
