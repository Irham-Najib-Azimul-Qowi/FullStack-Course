# 04. Bagaimana Cara Kerjanya? (Fetch API) 📡

Selamat tinggal AJAX / jQuery `$.ajax`.
Selamat datang **Fetch API**.

Ini adalah cara browser mengambil data dari API (Backend Laravel kita) secara *Asynchronous*.

### Asynchronous? Apa itu? ⏳
Bayangkan kamu pesan kopi (Request).
Kamu **TIDAK** berdiri diam di depan kasir sampai kopi jadi (Synchronous).
Kamu duduk, main HP, ngobrol (Code lain jalan terus).
Nanti saat kopi jadi, pelayan panggil kamu (Promise Resolved).

### Cara Pakai `fetch`
Ada 2 gaya:

#### Gaya 1: `.then()` (Lama tapi klasik)
```javascript
fetch('https://api.nexastore.com/products')
    .then(response => response.json()) // Ubah jadi JSON
    .then(data => {
        console.log(data); // Hore data dapat!
    })
    .catch(error => {
        console.error("Gagal bos:", error);
    });
```

#### Gaya 2: `Async / Await` (Modern & Favorit)
Kodenya lebih mirip synchronous (baca dari atas ke bawah).
```javascript
const ambilData = async () => {
    try {
        const response = await fetch('https://api.nexastore.com/products');
        const data = await response.json();
        console.log(data);
    } catch (error) {
        console.log("Error:", error);
    }
};
```
Kata kunci `await` artinya: *"Tunggu baris ini selesai dulu, baru lanjut ke bawah."*
Sangat mudah dibaca!
