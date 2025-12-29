# 08. Kesalahan Umum Pemula ⚠️

Saat pindah dari React ke Vue (atau sebaliknya), sering terjadi "gegar budaya".

### 1. Lupa `.value` pada `ref` 🤦‍♂️
Di React: `setCount(count + 1)`.
Di Vue (script): `count.value++`.
Kalau kamu akses `count` doang di script, dia itu Object. Harus `.value`.
Tapi di HTML (template), GAK PERLU `.value`. (Vue otomatis bukain buat kamu).
Ini sering bikin error `[object Object]`.

### 2. Satu Elemen Pembungkus
Sama kayak React, Vue 2 menuntut 1 elemen pembungkus `<template><div>...</div></template>`.
Tapi di Vue 3, kamu **BEBAS** punya banyak elemen root.
React masih mengejar fitur ini (Fragment).

### 3. Bingung v-model vs :value
- `<input :value="nama">` -> Cuma nampilin (One way).
- `<input v-model="nama">` -> Nampilin DAN Update (Two way).
Kalau mau bikin form input, SELALU pakai `v-model`.

### 4. Lupa `return` (di Setup normal)
Kalau kamu pakai `setup()` biasa (bukan `<script setup>`), kamu wajib return variabel yang mau dipakai di HTML.
Tapi kalau pakai `<script setup>`, semua otomatis ke-return. Makanya kita pakai `<script setup>`.
