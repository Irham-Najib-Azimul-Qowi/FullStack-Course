# 02. Apa Itu Vue.js? (Directives Power) ⚡

Vue dikenal dengan **Directives**.
Yaitu atribut khusus HTML yang diawali huruf `v-`.
Ini membuat HTML kita jadi punya "Kekeuatan Super".

### 3 Jurus Andalan Vue

#### 1. `v-if` (Kondisi)
Gak perlu ternary operator `? :` yang ribet kayak React.
```html
<div v-if="stok > 0">Ada Barang</div>
<div v-else>Habis Bos</div>
```
Sangat mudah dibaca manusia!

#### 2. `v-for` (Looping)
Gak perlu `map()` function.
```html
<ul>
  <li v-for="item in products">
    {{ item.name }}
  </li>
</ul>
```
Mirip `foreach` di PHP/Laravel Blade kan? Makanya anak Laravel suka Vue.

#### 3. `v-model` (Binding)
Menyambungkan inputan user dengan variabel data secara otomatis.
Ubah input -> Data berubah.
Ubah data -> Input berubah.
Magic! 🎩

### Reactivity System
Sama seperti React, Vue juga Reaktif.
Tapi cara kerjanya di belakang layar beda (Vue pakai Proxy).
Hasilnya sama: **Ubah data, Layar update sendiri.**
