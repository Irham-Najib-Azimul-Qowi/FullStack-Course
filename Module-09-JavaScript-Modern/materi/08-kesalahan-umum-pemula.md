# 08. Kesalahan Umum Pemula ⚠️

### 1. CORS Error (Musuh Bebuyutan Frontend) 🛑
**Error**: `Access to fetch ... has been blocked by CORS policy`.
**Artinya**: Browser curiga. "Hei, kamu buka website di `localhost:8000` kok minta data ke `api.google.com`? Bahaya!".
**Solusi**: Karena kita akses `test-api.html` di domain yang sama (`localhost:8000`), aman. Tapi nanti kalau beda domain (React di `port 3000`, Laravel di `port 8000`), kita harus install library `laravel-cors` di Backend. (Laravel 11 sudah otomatis support).

### 2. Lupa `await` ⏳
Salah: `const data = fetch(url);`
Console: `Promise { <pending> }`.
Benar: `const data = await fetch(url);`
Ingat: Fetch itu janji (promise), harus ditungguin dulu biar jadi barang.

### 3. Masalah Scope `var` vs `let`
Jangan pernah campur aduk.
Kalau sudah pakai `let`, lupakan `var`.

### 4. Backtick vs Petik Satu
Salah: `'Halo ${nama}'` (Ini string biasa, variabel gak kebaca).
Benar: `` `Halo ${nama}` `` (Pakai backtick sebelah tombol angka 1).

### 5. `Arrow Function` tanpa Kurung Kurawal
Kalau satu baris, boleh tanpa return.
`const kali = (a, b) => a * b;` (Otomatis return).
Kalau pakai kurung kurawal, WAJIB tulis return.
`const kali = (a, b) => { return a * b; }`
Kalau lupa `return`, hasilnya `undefined`.
