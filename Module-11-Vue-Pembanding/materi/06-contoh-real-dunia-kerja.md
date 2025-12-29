# 06. Contoh Real Dunia Kerja: List Produk & Props 📦

Sama seperti React, Vue juga punya komponen dan props.

### 1. Komponen Anak (`ProductCard.vue`)

```html
<script setup>
// Terima Props
defineProps(['nama', 'harga', 'stok'])
</script>

<template>
  <div class="card">
    <h3>{{ nama }}</h3>
    <p>Rp {{ harga }}</p>
    
    <!-- Conditional Rendering (v-if) -->
    <button v-if="stok > 0">Beli</button>
    <button v-else disabled>Habis</button>
  </div>
</template>

<style scoped>
  .card { border: 1px solid #ccc; padding: 10px; }
</style>
```

### 2. Komponen Induk (`App.vue`)

```html
<script setup>
import ProductCard from './ProductCard.vue'

const products = [
  { id: 1, nama: "Kopi", harga: 5000, stok: 10 },
  { id: 2, nama: "Teh", harga: 3000, stok: 0 }
]
</script>

<template>
  <h1>Menu Warkop</h1>
  
  <!-- Looping (v-for) -->
  <ProductCard 
    v-for="item in products" 
    :key="item.id"
    :nama="item.nama"
    :harga="item.harga"
    :stok="item.stok"
  />
</template>
```

Lihat betapa bersihnya tag `<template>`. Tidak ada `{}` yang memusingkan untuk logic if/loop.
Semua diurus oleh `v-if` dan `v-for`.
