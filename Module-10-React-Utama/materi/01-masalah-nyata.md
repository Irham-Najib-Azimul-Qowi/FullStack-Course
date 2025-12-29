# 01. Cerita Masalah Nyata 😫

## Derita "Copy Paste" HTML

Bayangkan kamu bikin Website Toko Online pakai HTML biasa.
Kamu punya 100 produk. Berarti kamu nulis kode ini 100 kali:

```html
<!-- Produk 1 -->
<div class="card">
    <img src="sepatu.jpg">
    <h3>Sepatu Nike</h3>
    <p>Rp 500.000</p>
    <button>Beli</button>
</div>
<!-- Produk 2... Produk 3... sampai 100 -->
```

### Masalahnya: Revisi Desain ☠️
Tiba-tiba Bos bilang: *"Tombol 'Beli' warnanya ganti merah dong, terus posisinya pindah ke atas harga."*

Mampus.
Kamu harus ngedit **100 TEMPAT** secara manual.
Salah edit satu, tampilan berantakan.
Ini alasan kenapa programmer Frontend zaman dulu sering lembur.

### Masalahnya: Interaksi Ribet
Bos bilang lagi: *"Kalau tombol diklik, angkanya nambah, tapi jangan refresh halaman ya."*
Pakai JavaScript biasa (jQuery) bisa, tapi kodenya bakal panjang dan *spaghetti*.

---

## Solusi: React Component 🧩

Dengan React, kamu cuma bikin **SATU** cetakan (Component):

```jsx
function ProductCard({ nama, harga, gambar }) {
    return (
        <div class="card">
            <img src={gambar} />
            <button>Beli</button> <!-- Pindah sini sekali, berubah di 1000 produk -->
            <h3>{nama}</h3>
            <p>{harga}</p>
        </div>
    )
}
```

Saat ada revisi desain, kamu cuma ubah di satu file itu.
Otomatis 100 produk di halamanmu berubah semua.
Kerja cerdas, bukan kerja keras.
