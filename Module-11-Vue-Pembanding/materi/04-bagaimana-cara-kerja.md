# 04. Bagaimana Cara Kerjanya? (Options vs Composition) ⚙️

Vue punya 2 gaya coding. Ini yang sering bikin bingung pemula.

### Gaya 1: Options API (Klasik) 🏛️
Ini gaya lama (Vue 2), tapi masih sangat populer karena SANGAT RAPI.
Kode dikelompokkan berdasarkan "Jenisnya".

```javascript
export default {
    data() {
        return { count: 0 } // Tempat Variabel
    },
    methods: {
        increment() { this.count++ } // Tempat Fungsi
    },
    mounted() {
        console.log("Aplikasi jalan!") // Tempat Lifecycle
    }
}
```
Otak kita mudah mencerna: *"Oh, mau cari fungsi? Lihat di kotak methods."*

### Gaya 2: Composition API (Modern - Mirip React) 🚀
Gaya baru (Vue 3). Kode dikelompokkan berdasarkan "Fitur".
Sangat mirip React Hooks.

```javascript
<script setup>
import { ref } from 'vue'

const count = ref(0) // State
const increment = () => count.value++ // Function
</script>
```
Lebih ringkas, tapi butuh pemahaman JS Modern yang lebih kuat.

Di modul ini kita pakai **Composition API** agar kamu tidak kaget karena mirip React.
