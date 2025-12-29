# 05. Contoh Sederhana: Counter App 🧮

Di React, kita tidak pakai variabel biasa (`let count = 0`) untuk data yang berubah di layar.
Kita pakai **STATE**.

### Apa itu State?
State adalah "Ingatan" komponen. Kalau State berubah, komponen akan menggambar ulang dirinya sendiri (Re-render).

### Kode: `src/App.jsx`

```jsx
import { useState } from 'react' // 1. Import Hook

function App() {
  // 2. Definisi State
  // belanja: nama variabel
  // setBelanja: tombol pengubah variabel
  // 0: nilai awal
  const [belanja, setBelanja] = useState(0)

  // 3. Fungsi Tambah
  const tambah = () => {
    setBelanja(belanja + 1)
  }

  return (
    <div style={{ padding: '20px' }}>
      <h1>Keranjang Belanja</h1>
      
      {/* 4. Tampilkan State */}
      <p>Jumlah barang: {belanja}</p>

      {/* 5. Tombol Interaksi */}
      <button onClick={tambah}>Tambah Barang (+)</button>
      
      {/* Reset */}
      <button onClick={() => setBelanja(0)} style={{ marginLeft: '10px' }}>
        Kosongkan
      </button>
    </div>
  )
}

export default App
```

### Coba Sendiri
Copy kode di atas ke file `src/App.jsx` di project Vite kamu.
Lihat di browser (`http://localhost:5173`).
Klik tombol tambah. Angkanya berubah instan kan?
Itulah **Reactive Programming**.
