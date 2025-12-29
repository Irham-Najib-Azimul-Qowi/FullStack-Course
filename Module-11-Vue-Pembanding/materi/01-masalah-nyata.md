# 01. Cerita Masalah Nyata 😫

## Derita "Boilerplate" React

Mari jujur. React itu agak cerewet.
Mau bikin input form aja kode-nya panjang:

**React Way:**
```jsx
const [nama, setNama] = useState("");
<input value={nama} onChange={(e) => setNama(e.target.value)} />
```
Harus bikin state manual, harus bikin event handler manual.

---

## Solusi: Keajaiban Vue ✨

Di Vue, codingan di atas jadi super pendek:

**Vue Way:**
```html
<input v-model="nama" />
```
SELESAI.

Vue otomatis mengurus state, event, update, semuanya.
Ini disebut **Two-Way Data Binding**.
Programmer PHP (Laravel) biasanya lebih suka gaya ini karena mirip HTML biasa yang dikasih "Micin" (Penyedap rasa).

### Jadi, Vue Lebih Bagus?
Tergantung.
- **Vue**: Bagus untuk development cepat, kode ringkas, pemula.
- **React**: Bagus untuk skala raksasa, fleksibilitas tinggi, lowongan kerja internasional.

Kita belajar Vue supaya kamu tahu: *"Oh, ternyata ada cara yang lebih santai untuk bikin Frontend."*
