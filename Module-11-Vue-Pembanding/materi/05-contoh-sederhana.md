# 05. Contoh Sederhana: Counter App (Vue Version) 🧮

Mari kita bandingkan kode Counter App di React vs Vue.

### React Version (yang sudah kamu pelajari)
```jsx
import { useState } from 'react'
function App() {
  const [count, setCount] = useState(0)
  return <button onClick={() => setCount(count + 1)}>Hitung: {count}</button>
}
```

### Vue Version (script setup)
Buat file `App.vue`:

```html
<script setup>
import { ref } from 'vue'
const count = ref(0)
</script>

<template>
  <button @click="count++">Hitung: {{ count }}</button>
</template>
```

### Bedanya?
1.  **HTML Terpisah**: Di Vue, HTML ada di tag `<template>`, bukan di dalam JS (`return (...)`).
2.  **`@click`**: Vue pakai tanda `@` untuk event, React pakai `onClick`.
3.  **Direct Mutation**: `count++`. Di React GABOLEH, harus `setCount`.

Terasa lebih "HTML banget" kan?
