# 07. Kaitan dengan Project: Vue di Halaman Statis 🍃

Karena project utama kita pakai React, kita tidak akan install Vue pakai Vite di project ini.
Tapi, kita akan coba **Kekuatan Spesial Vue**: Jalan tanpa Build Tool.

### Misi: "Vue Playground" di Public Folder
Ingat file `test-api.html` di Modul 9?
Mari kita rewrite pakai Vue. Jauh lebih pendek.

1.  Buat file `public/test-vue.html` di project Laravel `nexa-store`.
2.  Isi kodenya:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Vue CDN Magic</title>
    <!-- Import Vue dari Internet -->
    <script src="https://unpkg.com/vue@3/dist/vue.global.js"></script>
</head>
<body>

    <div id="app">
        <h1>{{ judul }}</h1>
        
        <p v-if="loading">Sedang mengambil data...</p>
        
        <ul>
            <li v-for="item in products">
                {{ item.name }} - Rp {{ item.price }}
            </li>
        </ul>
        
        <button @click="ambilData">Refresh Data</button>
    </div>

    <script>
        const { createApp, ref } = Vue

        createApp({
            setup() {
                const judul = ref('Halo Vue dari Laravel!')
                const products = ref([])
                const loading = ref(false)

                const ambilData = async () => {
                    loading.value = true
                    const res = await fetch('http://127.0.0.1:8000/api/products')
                    const json = await res.json()
                    products.value = json.data
                    loading.value = false
                }

                // Panggil sekali pas buka
                ambilData()

                return { judul, products, loading, ambilData }
            }
        }).mount('#app')
    </script>
</body>
</html>
```

Buka `localhost:8000/test-vue.html`.
Lihat? Tanpa `document.getElementById`, tanpa `createElement`, tanpa `innerHTML`.
Data JSON langsung berubah jadi HTML list secara otomatis.
Itulah yang disebut **Declarative Rendering**.
