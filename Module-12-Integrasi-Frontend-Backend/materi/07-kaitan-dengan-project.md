# 07. Kaitan dengan Project: Halaman Login Nexa Store 🚪

Kita akan membangun fitur Login sesungguhnya.

### 1. Install Axios
`npm install axios` di folder `nexa-store-frontend`.

### 2. Buat `api.js`
Ikuti panduan Materi 06. Buat file `src/api.js`.

### 3. Buat Component `Login.jsx`
Buat file `src/Login.jsx`.

```jsx
import { useState } from 'react';
import api from './api';

function Login() {
    const [email, setEmail] = useState('');
    const [password, setPassword] = useState('');
    const [message, setMessage] = useState('');

    const handleLogin = async (e) => {
        e.preventDefault(); // Cegah reload halaman
        setMessage('Sedang login...');

        try {
            // Tembak API
            const response = await api.post('/login', {
                email: email,
                password: password
            });

            // Sukses
            setMessage('Login Berhasil!');
            const token = response.data.token;
            
            // Simpan Token
            localStorage.setItem('token', token);
            
            // Cek di Console
            console.log("Token tersimpan:", token);
            
            // (Nanti kita redirect ke dashboard di sini)

        } catch (error) {
            // Gagal
            console.error(error);
            setMessage('Login Gagal: ' + (error.response?.data?.message || 'Server Error'));
        }
    };

    return (
        <div style={{ maxWidth: '400px', margin: '50px auto' }}>
            <h2>Login Nexa Store</h2>
            <form onSubmit={handleLogin}>
                <div style={{ marginBottom: '10px' }}>
                    <label>Email:</label><br/>
                    <input 
                        type="email" 
                        value={email}
                        onChange={(e) => setEmail(e.target.value)}
                        required
                        style={{ width: '100%', padding: '8px' }}
                    />
                </div>
                <div style={{ marginBottom: '10px' }}>
                    <label>Password:</label><br/>
                    <input 
                        type="password" 
                        value={password}
                        onChange={(e) => setPassword(e.target.value)}
                        required
                        style={{ width: '100%', padding: '8px' }}
                    />
                </div>
                <button type="submit" style={{ width: '100%', padding: '10px' }}>Masuk</button>
            </form>
            <p>{message}</p>
        </div>
    );
}

export default Login;
```

### 4. Pasang di App.jsx
Ubah `App.jsx` biar nampilin Login dulu.
```jsx
import Login from './Login'
function App() {
  return <Login />
}
export default App
```

### 5. Tes
Buka `localhost:5173`.
Coba login pakai user admin (`admin@nexastore.com` / `rahasia123`) yang kamu buat di Modul 8.
Kalau tulisan "Login Berhasil!" muncul...
SELAMAT! Frontend dan Backend kamu sudah menikah sah. 💍
