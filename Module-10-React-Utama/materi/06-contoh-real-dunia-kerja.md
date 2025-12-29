# 06. Contoh Real Dunia Kerja: Komponen Produk (Props) 📦

Di Nexa Store, kita akan menampilkan ratusan produk.
Kita butuh komponen **ProductCard**.
Komponen ini butuh data (Nama, Harga, Gambar) yang dikirim dari induknya. Data kiriman ini disebut **PROPS**.

### 1. Buat Komponen Anak (`ProductCard.jsx`)
Buat file baru: `src/ProductCard.jsx`.

```jsx
// PROPS diterima sebagai parameter fungsi
function ProductCard({ nama, harga, stok }) {
  return (
    <div style={{ border: '1px solid #ccc', padding: '10px', margin: '10px', borderRadius: '8px' }}>
      <h3>{nama}</h3>
      <p>Harga: Rp {harga}</p>
      
      {/* Logic Sederhana: Kalau stok 0, tulis Habis */}
      {stok > 0 ? (
        <button>Beli Sekarang</button>
      ) : (
        <button disabled style={{ backgroundColor: 'gray' }}>Stok Habis</button>
      )}
    </div>
  )
}

export default ProductCard
```

### 2. Panggil di Induk (`App.jsx`)

```jsx
import ProductCard from './ProductCard'

function App() {
  return (
    <div>
      <h1>Daftar Produk Nexa</h1>
      
      <div style={{ display: 'flex' }}>
        {/* Panggil komponen berulang kali dengan PROPS beda beda */}
        <ProductCard nama="Sepatu Nike" harga="500.000" stok={10} />
        <ProductCard nama="Laptop Asus" harga="15.000.000" stok={5} />
        <ProductCard nama="Raket Rusak" harga="50.000" stok={0} />
      </div>
    </div>
  )
}

export default App
```

### Hasilnya
Kamu punya 3 kotak produk yang rapi.
Yang satu tombolnya "Beli Sekarang", yang terakhir tombolnya "Stok Habis" (abu-abu).
Logic tampilan (UI Logic) terbungkus rapi di dalam `ProductCard`. Induknya gak perlu pusing mikirin warna tombol.
