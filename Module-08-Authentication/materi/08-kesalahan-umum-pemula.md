# 08. Kesalahan Umum Pemula ⚠️

Masalah Security biasanya bikin pusing karena errornya irit bicara (cuma "Unauthorized").

### 1. Lupa Header `Authorization` 🤦‍♂️
Sudah login, sudah dapat token, tapi request tetap ditolak 401.
**Penyebab**: Kamu lupa menempelkan token di request berikutnya.
**Solusi**: Di Postman, tab **Auth** -> Type **Bearer Token** -> Paste tokenmu di situ.
Jangan ditempel di Body!

### 2. `plainTextToken` vs Token Object
Saat create token:
`$user->createToken('nama')` -> Ini BALIKANNYA OBJECT.
Kalau mau string tokennya, harus:
`$user->createToken('nama')->plainTextToken`
Hati-hati, pemula sering salah return Objectnya. Frontend jadi bingung.

### 3. Login Gak Pakai Hash 🔑
❌ Cara Salah: `if ($request->password == $user->password)`
Password di database itu TER-ENKRIPSI (Hash). Gak bisa dibandingin mentah-mentah.
✅ Cara Benar: `if (Hash::check($request->password, $user->password))`

### 4. Lupa `use` Facades
Error: `Hash not found`.
Solusi: Tambahkan `use Illuminate\Support\Facades\Hash;` di atas Controller.

### 5. Gak Logout (Token Sampah Menumpuk) 🗑️
Kalau user login 100 kali dan gak pernah logout, database tabel `personal_access_tokens` akan penuh dengan 100 token aktif untuk 1 user.
Biasakan implementasi fitur Logout yang menghapus token.
