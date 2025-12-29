# Tugas Latihan: JavaScript Modern Dojo 🏯

Lupakan PHP sejenak. Kita latihan senam jari JavaScript.
Kamu bisa tes codingan ini di Console Browser (klik kanan -> Inspect -> Console) atau di file HTML.

---

## Misi 1: Ganti Gaya Lama (Refactoring) ♻️
Ubah kode jadul ini menjadi ES6:

**Kode Jadul:**
```javascript
var nama = "Budi";
var umur = 20;
function perkenalan(n, u) {
    return "Nama saya " + n + ", umur saya " + u + " tahun.";
}
```

**Target (ES6):**
- Pakai `let`/`const`.
- Pakai Arrow Function.
- Pakai Template Literal backtick.

## Misi 2: Array Manipulation 🍱
Diketahui data nilai siswa:
`const nilai = [50, 80, 90, 30, 75, 100];`

Tugasmu (Pakai `filter` dan `map`):
1.  Ambil nilai yang LULUS saja (di atas 70).
2.  Ubah angka yang lulus itu jadi string: "Nilai: 80", "Nilai: 90".

## Misi 3: The API Hunter (Fetch) 🏹
Ini yang paling penting.
1.  Pastikan API Laravel `http://localhost:8000/api/products` jalan.
2.  Buat file `tugas-api.html`.
3.  Ambil data produk Nexa Store pakai `fetch()`.
4.  Tampilkan **HANYA NAMA BARANG** di console browser.

---

## checklist Keberhasilan ✅
- [ ] Paham bedanya `let` vs `const`.
- [ ] Bisa nulis `() => {}` tanpa mikir.
- [ ] Bisa melihat data JSON API sendiri di Console Browser.

Jika kamu sudah terbiasa dengan tanda panah `=>` dan kurung kurawal `{}`, berarti kamu siap menghadapi **REACT JS**.
