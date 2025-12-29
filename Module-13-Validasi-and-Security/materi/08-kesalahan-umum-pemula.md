# 08. Kesalahan Umum Pemula ⚠️

### 1. `authorize()` return false 🔒
Saat bikin Form Request baru, defaultnya `return false`.
Akibatnya: Error 403 Forbidden setiap mau submit.
**Solusi**: Ubah jadi `return true` (kecuali kamu mau validasi kepemilikan data di situ).

### 2. Validasi Unique saat Update 🐛
Saat Edit Profile, kalau kita tidak ubah email, validasi `unique:users` bakal teriak: *"Email sudah dipakai!"* (Padahal dipakai oleh diri sendiri).
**Solusi**: Rule unique harus mengecualikan ID sendiri.
`'email' => 'required|unique:users,email,' . $this->user()->id`

### 3. Lupa Header `Accept: application/json`
Kalau header ini lupa, Laravel akan melempar Redirect (kembali ke halaman sebelumnya) saat validasi gagal, BUKAN return JSON 422.
React bakal bingung (error Network / CORS).
Pastikan `api.js` kamu punya header ini.

### 4. Menampilkan Error Object Langsung
`{errors}` di React adalah Object. Gak bisa langsung di-render.
Salah: `<p>{errors}</p>`
Benar: `<p>{errors.email}</p>`
React akan error "Objects are not valid as a React child" kalau kamu coba render object mentah.
