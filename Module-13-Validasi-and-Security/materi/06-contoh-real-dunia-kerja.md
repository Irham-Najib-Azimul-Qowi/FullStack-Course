# 06. Contoh Real Dunia Kerja: Menangkap Error di Frontend 🎣

Backend sudah melempar error 422.
Sekarang tugas Frontend (React) menangkap dan menampilkannya.

### 1. Struktur Error 422 Laravel
Kalau validasi gagal, Laravel kirim JSON:
```json
{
    "message": "The given data was invalid.",
    "errors": {
        "email": ["Email sudah dipakai.", "Email tidak valid."],
        "password": ["Password minimal 8 karakter."]
    }
}
```

### 2. React Implementation (`Register.jsx`)

```jsx
const [errors, setErrors] = useState({}); // State buat nyimpen error

const handleSubmit = async (e) => {
    e.preventDefault();
    setErrors({}); // Reset error lama

    try {
        await api.post('/register', formData);
    } catch (err) {
        if (err.response.status === 422) {
            // Tangkap objek 'errors' dari Laravel
            setErrors(err.response.data.errors);
        }
    }
}

// Di JSX (Tampilan)
return (
    <form>
        <input name="email" ... />
        
        {/* Tampilkan Error Email kalau ada */}
        {errors.email && (
            <p style={{ color: 'red', fontSize: '12px' }}>
                {errors.email[0]}
            </p>
        )}
        
        <input name="password" ... />
        {errors.password && <p style={{color:'red'}}>{errors.password[0]}</p>}
    </form>
)
```

Hasilnya:
Saat user salah isi form, teks merah muncul tepat di bawah inputnya.
Sangat profesional.
