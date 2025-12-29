# 01. Cerita Masalah Nyata 😫

## Tragedi "Website Only"

Bayangkan Nexa Store sukses besar.
Bos datang: *"Kita harus bikin aplikasi Android biar orang bisa belanja sambil rebahan!"*

### Percobaan Gagal ❌
Developer Android mencoba mengambil data dari website kita.
Dia membuka `nexastore.com/products`.
Yang dia dapatkan adalah kode HTML:
`<html><body><h1>Sepatu Nike</h1><div class="color-red">...`

Aplikasi Android BINGUNG.
Android: *"Apa ini `<div>`? Apa ini `class`? Aku gak ngerti HTML! Aku aplikasi Java/Kotlin! Aku cuma butuh nama barang dan harga!"*

### The Parsing Nightmare 🕸️
Developer Android terpaksa bikin program rumit untuk membedah HTML itu (Scraping).
Tapi begitu kita ubah desain website dikit aja (misal ganti warna tombol), aplikasi Androidnya **CRASH**.

---

## Solusi: Bicara Pakai JSON (API) 🤝

Untuk melayani Android (dan iOS, dan React, dan Vue), kita butuh "Pintu Khusus".
Pintu ini tidak mengeluarkan HTML.
Pintu ini mengeluarkan data murni dalam format **JSON**.

**JSON be like:**
```json
{
  "nama": "Sepatu Nike",
  "harga": 500000,
  "stok": 12
}
```

Android: *"Nah! Ini baru jelas. Aku tinggal ambil kolom 'harga', beres!"*
iOS: *"Aku juga ngerti!"*
React: *"Aku juga!"*

Dengan membangun API, Backend Laravel kita bisa melayani SIAPAPUN.
Mau ditampilkan di kulkas pintar pun bisa, asal kulkasnya ngerti JSON.
Inilah cikal bakal **Full Stack Modern** (Backend API + Frontend React).
