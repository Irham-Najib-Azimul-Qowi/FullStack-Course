# 02. Apa Itu ES6? (The Modern Toolset) 🛠️

ES6 bukan bahasa baru. Itu tetap JavaScript, tapi dengan "Senjata Baru".
Bayangkan tentara yang ganti senjata dari bambu runcing ke senapan mesin.

Berikut 5 Senjata Utama yang WAJIB kamu hafal di luar kepala:

### 1. `let` & `const` (Pengganti `var`)
- **`const`**: Untuk nilai yang GAK BOLEH berubah (Konstanta). (Contoh: `const API_URL = '...'`).
- **`let`**: Untuk nilai yang BOLEH berubah. (Contoh: `let skor = 0`).
- **`var`**: JANGAN DIPAKAI LAGI. Kubur dalam-dalam.

### 2. Arrow Function `() =>`
Cara nulis fungsi yang super singkat.
Lama:
```javascript
function kali(a, b) {
    return a * b;
}
```
Baru:
```javascript
const kali = (a, b) => a * b;
```
React isinya Arrow Function semua. Jadi biasakan mata kamu.

### 3. Template Literal (Backticks)
Pakai tanda petik miring (posisi di bawah tombol Esc).
Bisa masukin variabel langsung pakai `${Variable}`.
```javascript
const sapa = `Halo ${nama}, apa kabar?`;
```

### 4. Destructuring (Bongkar Paket)
Cara cepat ambil isi Array/Object.
```javascript
const user = { name: "Budi", age: 20 };
// Lama:
// var n = user.name;
// Baru:
const { name, age } = user;
```

### 5. Modules (Import/Export)
Cara memecah kode ke banyak file.
`import React from 'react';`
Ini fondasi framework modern.
