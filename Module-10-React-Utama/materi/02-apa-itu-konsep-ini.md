# 02. Apa Itu React? (Bukan Sekedar HTML) ⚛️

React adalah **Library JavaScript** untuk membangun User Interface (UI).
Dibuat oleh Facebook (sekarang Meta) karena mereka pusing ngurusin ribuan komponen di Facebook.com.

### 3 Pilar Utama React

#### 1. JSX (JavaScript XML)
Ini yang bikin aneh di awal.
Kamu nulis HTML **DI DALAM** JavaScript.
```jsx
const elemen = <h1>Halo Dunia!</h1>;
```
Jangan panik. Ini bukan santet. Ini fitur biar kita bisa nyelipin logika coding (Looping, If-Else) langsung di tampilan.

#### 2. Component System
Setiap bagian website adalah komponen.
- Tombol = Component.
- Form = Component.
- Navbar = Component.
Komponen bisa punya "Anak" (Child Component).

#### 3. Virtual DOM (Rahasia Kecepatan) ⚡
React itu pintar.
Saat ada data berubah (misal angka like nambah), React **TIDAK** menggambar ulang seluruh halaman.
Dia cuma mengganti **angka itu saja**.
Makanya Facebook/Instagram terasa sangat cepat dan smooth.

---

### React vs Laravel Blade
- **Blade**: Server masak HTML, kirim ke Browser. (Tiap klik link, layar putih dulu/reload).
- **React**: Browser dikasih "Bahan Mentah" (JS), Browser yang masak sendiri. (Klik link langsung berubah instan).

Kita akan pakai React untuk membangun **Nexa Store Frontend** yang terpisah dari Laravel Backend.
