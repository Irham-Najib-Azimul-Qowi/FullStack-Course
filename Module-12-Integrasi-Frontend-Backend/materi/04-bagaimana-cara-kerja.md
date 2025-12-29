# 04. Bagaimana Cara Kerjanya? (Login Architecture) 🗝️

Ini adalah alur yang akan kita bangun.

### Langkah 1: Setup Axios
Kita tidak pakai `axios` mentah-mentah di setiap komponen.
Kita buat **Satu Pintu Utama** (`api.js`).

```javascript
import axios from 'axios';

const api = axios.create({
    baseURL: 'http://localhost:8000/api',
    headers: {
        'Accept': 'application/json'
    }
});

// Interceptor: Setiap request, tempelkan token otomatis
api.interceptors.request.use((config) => {
    const token = localStorage.getItem('token');
    if (token) {
        config.headers.Authorization = `Bearer ${token}`;
    }
    return config;
});

export default api;
```

### Langkah 2: Proses Login (Event Handler)
Di dalam komponen `Login.jsx`:

```javascript
const handleLogin = async (e) => {
    e.preventDefault();
    try {
        // 1. Tembak API
        const response = await api.post('/login', { email, password });
        
        // 2. Simpan Token
        localStorage.setItem('token', response.data.token);
        
        // 3. Pindah Halaman
        window.location.href = '/dashboard';
        
    } catch (error) {
        alert("Login Gagal!");
    }
}
```

### Langkah 3: Ambil Data (Protected)
Di halaman `Dashboard.jsx`, kita tinggal panggil API.
Kita TIDAK PERLU mikirin token lagi, karena sudah ditempel otomatis oleh **Interceptor** di Langkah 1.

```javascript
useEffect(() => {
    api.get('/products')
       .then(res => setProducts(res.data.data));
}, []);
```

Semudah itu!
Complex setup di awal (api.js), tapi Easy life di akhir.
