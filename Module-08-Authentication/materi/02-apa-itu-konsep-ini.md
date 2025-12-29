# 02. Apa Itu Authentication vs Authorization? 🔐

Sering tertukar, padahal beda.

### 1. Authentication (Siapa Kamu?)
Ini proses pengecekan identitas.
- User input Email & Password.
- Server cek di Database.
- Kalau cocok, User dinyatakan **Authenticated**.
- Output: Dapat Token.

### 2. Authorization (Boleh Ngapain?)
Ini proses pengecekan hak akses.
- Oke, kamu Budi. Tapi apakah Budi boleh menghapus data produk?
- Kalau Budi cuma "Member", dia ditolak (Forbidden 403).
- Kalau Budi "Admin", dia diizinkan.

---

## Session vs Token

| Fitur | Session (Website) | Token (API) |
| :--- | :--- | :--- |
| **Penyimpanan** | Di Server (RAM/File) | Di Client (HP/React) |
| **Sifat** | Stateful (Server Ingat) | Stateless (Server Lupa) |
| **Cocok Untuk** | Browser Tradisional | Mobile Apps, React, Vue |
| **Masa Berlaku** | Logout / Browser Tutup | Sampai Token Expired / Revoked |

Di Modul ini kita fokus ke **TOKEN (Sanctum)**.
Karena target kita adalah membuat API untuk React & Android.
