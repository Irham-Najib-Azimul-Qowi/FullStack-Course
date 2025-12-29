# 05. Contoh Sederhana: Manipulasi Array 🍱

Di React, kita akan SERING BANGET mengolah Array.
Lupakan `for loop` biasa. Gunakan **Map** dan **Filter**.

### Kasus: Data Dagangan
```javascript
const products = [
    { id: 1, name: "Indomie", price: 3000, active: true },
    { id: 2, name: "Telur", price: 2000, active: true },
    { id: 3, name: "Raket", price: 100000, active: false } // Raket habis
];
```

### 1. Filter (Saring) 🔍
Kita mau ambil barang yang `active: true` saja.
```javascript
const barangJualan = products.filter(p => p.active === true);
// Hasil: Cuma Indomie dan Telur. Raket hilang.
```

### 2. Map (Ubah Bentuk) 🎨
Kita mau ubah array object jadi array string HTML.
```javascript
const htmlList = products.map(p => `<li>${p.name} - Rp ${p.price}</li>`);
// Hasil:
// ["<li>Indomie - Rp 3000</li>", "<li>Telur - Rp 2000</li>", ...]
```

### Kapan dipakai di React?
- **Filter**: Untuk fitur pencarian/kategori.
- **Map**: Untuk menampilkan list barang ke layar.

Kuasai 2 jurus ini, hidupmu aman.
