# 08. Kesalahan Umum Pemula ⚠️

Banyak pemula bingung di konsep dasar ini. Akibatnya fatal saat masuk coding.
Hindari kesalahan ini:

### 1. Mengira "Inspect Element" Bisa Hack Website 🕵️‍♂️
Pernah lihat tutorial "Cara Hack Facebook pakai Inspect Element"?
Itu bohong besar.

Saat kamu klik kanan -> Inspect Element -> lalu ganti saldo ATM kamu jadi "1 Milyar".
Itu **HANYA BERUBAH DI BROWSER KAMU (CLIENT)**.
Di Database Bank (Server), saldomu tetap Rp 0.

Ingat prinsip **Centralized Data**. Server adalah pemegang kebenaran mutlak.
Apa yang kamu ubah di Client tidak ngaruh ke Server kecuali kamu kirim Request resmi.

### 2. Menyatukan Logika di Frontend (Bahaya!) 💣
Jangan pernah menaruh logika penting di Frontend.
Contoh salah:
*Menghitung harga total di JavaScript browser.*

User curang bisa mematikan JavaScript, atau mengedit harga jadi Rp 1 sebelum dikirim ke server.
**SELALU HITUNG ULANG DI BACKEND.**
Backend tidak boleh percaya 100% pada data dari Client. Backend harus curigaan.

### 3. Bingung "Kodenya Jalan di Mana?" 🤷
- Kode PHP/Laravel jalan di **SERVER**. (User tidak bisa lihat kodenya).
- Kode HTML/CSS/JS jalan di **BROWSER USER**. (User bisa lihat kodenya).

Jangan mencoba panggil fungsi PHP dari dalam file JavaScript secara langsung. Mereka beda alam. Mereka cuma bisa ngobrol lewat **API**.

---

## ✅ Selesai Modul 1!
Sekarang kamu sudah paham konsepnya.
Saatnya kita buktikan teori "Client itu bisa dimanipulasi" di tugas latihan.

Lanjut ke folder `/tugas`.
