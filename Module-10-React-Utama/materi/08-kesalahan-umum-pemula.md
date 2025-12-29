# 08. Kesalahan Umum Pemula ⚠️

React itu ketat. Kalau kamu melanggar aturan, dia akan error atau ngebug parah.

### 1. Mengubah State Langsung (Mutation) 🚫
Salah:
`belanja = 5;`
Benar:
`setBelanja(5);`
**Kenapa?** React tidak tahu kalau variabel `belanja` berubah kalau kamu tidak pakai fungsi `set...`. Halaman tidak akan update.

### 2. Return Multiple Elements tanpa Pembungkus 📦
Salah:
```jsx
return (
  <h1>Judul</h1>
  <p>Paragraf</p>
)
```
Benar:
```jsx
return (
  <div>
    <h1>Judul</h1>
    <p>Paragraf</p>
  </div>
)
```
**Kenapa?** Fungsi JS cuma boleh me-return SATU nilai. JSX itu aslinya objek JS.

### 3. Lupa `export default` 👻
Bikin komponen `ProductCard.jsx` capek-capek, tapi lupa baris terakhir:
`export default ProductCard;`
Saat di-import di `App.jsx`, error: *"Attempted to import error: 'ProductCard' does not contain a default export"*.

### 4. Hooks di dalam Loop/If (Rules of Hooks) 🛑
Salah:
```jsx
if (admin) {
  const [data, setData] = useState(0); // ERROR!
}
```
**Aturan:** Semua `useState`, `useEffect` harus ditaruh di **Paling Atas** fungsi komponen. Tidak boleh di dalam if, for, atau function lain.

### 5. `class` vs `className`
Di HTML biasa kita pakai `class="btn"`.
Di JSX (React), kita WAJIB pakai `className="btn"`.
Karena kata `class` sudah dipakai oleh bahasa JavaScript (untuk bikin Class OOP).
