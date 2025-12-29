# 04. Bagaimana Cara Kerjanya? (Setup Vite) ⚡

Lupakan folder `public` di Laravel. Kita bikin folder project BARU khusus Frontend.
Jadi nanti kamu punya 2 folder project:
1.  `nexa-store` (Backend Laravel).
2.  `nexa-store-frontend` (Frontend React).

### Langkah 1: Install React via Vite
Buka terminal di folder `UPSKILL/Fullstack`. (Jangan di dalam folder laravel).
Ketik:
`npm create vite@latest nexa-frontend`

Nanti ditanya:
- Select framework: **React**
- Select variant: **JavaScript** (Kita belum pakai TypeScript dulu biar gak pusing).

### Langkah 2: Masuk & Install
```bash
cd nexa-frontend
npm install
npm run dev
```

### Langkah 3: Bedah Struktur 📂
Buka di VS Code.
- `index.html`: Pintu masuk utama (Cuma ada satu `div id="root"`).
- `src/main.jsx`: File sakti yang menyuntikkan React ke `div root` tadi.
- `src/App.jsx`: Ini komponen utamamu. "Halaman Depan".

### JSX Rules (Hukum Rimba) 📜
1.  **Component** adalah Function yang me-return UI.
2.  Nama Component WAJIB Huruf Besar (`App` bukan `app`).
3.  Harus ada **satu induk pembungkus**.
    - Salah: `return <h1>A</h1> <h2>B</h2>` (Ada 2 induk).
    - Benar: `return <div> <h1>A</h1> <h2>B</h2> </div>` (Dibungkus div).
    - Atau pakai Fragment kosong: `return <> ... </>`.
