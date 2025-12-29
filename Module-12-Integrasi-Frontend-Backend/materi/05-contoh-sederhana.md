# 05. Contoh Sederhana: Panggil API Publik 📡

Sebelum masuk ke Login yang ribet, kita coba panggil API Publik dulu.
Kita akan pakai `axios` langsung (tanpa interceptor dulu) biar paham dasarnya.

### 1. Install Axios
Di terminal frontend:
`npm install axios`

### 2. Kode Component (`PublicProduct.jsx`)

```jsx
import { useEffect, useState } from 'react'
import axios from 'axios'

function PublicProduct() {
  const [products, setProducts] = useState([])
  
  useEffect(() => {
    // Axios request
    axios.get('http://localhost:8000/api/products')
      .then(response => {
        // Axios membungkus datanya di dalam properti .data
        // Jadi kita akses response.data.data (karena format data kita {meta, data})
        setProducts(response.data.data)
      })
      .catch(error => {
        console.error("Gagal ambil data:", error)
      })
  }, []) // Array kosong [] artinya jalankan sekali saat mounted

  return (
    <div>
      <h2>Daftar Produk Publik</h2>
      <ul>
        {products.map(p => (
          <li key={p.id}>{p.name} - Rp {p.price}</li>
        ))}
      </ul>
    </div>
  )
}

export default PublicProduct
```

### Troubleshooting CORS
Kalau muncul error merah **CORS**, pastikan kamu sudah melakukan "Project Connection" di Materi 07.
Tetapi jika masih error, coba jalankan perintah ini di Backend Laravel:
`php artisan config:clear`
`php artisan route:clear`
Dan pastikan file `config/cors.php` di Laravel bagian `paths` mencakup `'api/*'`.
