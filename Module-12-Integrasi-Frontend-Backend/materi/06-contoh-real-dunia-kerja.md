# 06. Contoh Real Dunia Kerja: `api.js` Service 🏭

Di project besar, kita **HARAM** menulis URL `http://localhost:8000` berulang-ulang di setiap file.
Kalau URL server ganti, mampus kita edit 100 file.

Kita harus punya **Centralized API Service**.

### 1. Buat File `src/api.js`
```javascript
import axios from 'axios';

const api = axios.create({
    // Nanti 'http://localhost:8000' ini bisa diganti jadi variabel environment (VITE_API_URL)
    baseURL: 'http://localhost:8000/api', 
    headers: {
        'Accept': 'application/json',
        'Content-Type': 'application/json'
    }
});

export default api;
```

### 2. Cara Pakai di Component
Di komponen mana saja (`Login.jsx`, `Register.jsx`, `Product.jsx`), kita tinggal import.

```jsx
import api from '../api'; // Import tools kita sendiri

function ComponentGue() {
  const request = () => {
     // Gak perlu tulis http://localhost... lagi. Cukup endpointnya.
     api.get('/products').then(...) 
  }
}
```

Ini membuat kodemu bersih, rapi, dan mudah dirawat.
Prinsip **DRY (Don't Repeat Yourself)**.
