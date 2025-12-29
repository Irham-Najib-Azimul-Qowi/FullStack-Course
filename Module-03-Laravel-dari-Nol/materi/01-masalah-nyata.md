# 01. Cerita Masalah Nyata 😫

## Tragedi "Spaghetti Code"

Dahulu kala, sebelum ada Framework, programmer menulis kode seperti mie ayam yang diaduk: Semrawut.

### Masalah 1: Kode yang Bercampur Aduk 🍝
Dalam SATU file `index.php`, isinya ada:
1.  Koneksi Database (SQL)
2.  Logika Bisnis (PHP If-Else)
3.  Tampilan (HTML/CSS)

Kalau ada error di database, kamu harus ngubek-ngubek file yang isinya HTML.
Pusing? Banget. Ini disebut **Spaghetti Code**. Sulit dibaca, sulit diperbaiki.

### Masalah 2: Security yang Bolong 🔓
Di PHP Native, keamanan adalah tanggung jawabmu 100%.
- Lupa pasang proteksi CSRF? Website dihack.
- Lupa filter input? Database dihapus orang (SQL Injection).
Kamu lelah cuma buat jagain pintu, sampai lupa bangun fiturnya.

### Masalah 3: Kerja Lambat 🐢
Client minta fitur "Login".
Di PHP Native, kamu butuh 3 hari buat koding session, cookie, encryption, dll.
Padahal fitur Login itu di mana-mana sama. Kenapa harus bikin ulang terus?

---

## Solusi: Framework Laravel 🚀

Laravel datang bilang:
*"Hei, jangan pusing urusin keamanan dan struktur. Aku sudah siapkan SEMUANYA."*
- Mau Login? Sudah ada.
- Mau koneksi DB? Sudah ada.
- Mau kirim email? Sudah ada.

Kamu tinggal fokus: **Apa fitur unik aplikasi ini?**
Sisanya biar Laravel yang urus.
Inilah kenapa development pakai Laravel bisa 10x lebih cepat daripada PHP Native.
