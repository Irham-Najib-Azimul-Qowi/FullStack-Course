# 06. Contoh Real Dunia Kerja: Infinite Scroll 📜

Di aplikasi modern (Instagram/Tiktok), user jarang klik tombol "Next Page".
Mereka sukanya **Infinite Scroll**. Kalau mentok bawah, load lagi.

Ini butuh kerjasama Backend (Pagination) dan Frontend (React).

### Backend (Laravel)
```php
public function index() {
    return Product::paginate(5); // Kirim 5 dulu
}
```

### Frontend (React Logic)
```javascript
const [products, setProducts] = useState([]);
const [page, setPage] = useState(1);

const loadMore = async () => {
    const res = await api.get(`/products?page=${page}`);
    // Gabungkan data lama dengan data baru (Append)
    setProducts([...products, ...res.data.data]);
    setPage(page + 1);
}
```

Saat user scroll sampai bawah, panggil `loadMore()`.
Jadilah Infinite Scroll yang smooth dan hemat kuota!
