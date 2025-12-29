# 07. Kaitan dengan Project: Lahirnya Nexa Store Frontend 👶

Hari ini kita resmi memisahkan "Kepala" (Frontend) dari "Badan" (Backend).

### Misi Hari Ini: "Frontend Initialization"

1.  **Lokasi Folder**:
    Pastikan kamu berada di folder induk `UPSKILL/Fullstack`.
    Jadi nanti strukturnya sejajar:
    ```
    /UPSKILL/Fullstack
    ├── /Laravel-Job-Ready-Course-V3 (Folder modul belajar)
    ├── /nexa-store (Project Laravel Backend)
    └── /nexa-store-frontend (Project React Frontend yang mau kita buat)
    ```

2.  **Create Project**:
    Buka terminal (Git Bash / CMD).
    `npm create vite@latest nexa-store-frontend`
    - Framework: **React**
    - Variant: **JavaScript**

3.  **Install & Run**:
    ```bash
    cd nexa-store-frontend
    npm install
    npm run dev
    ```

4.  **Cleanup (Bersih-bersih)**:
    Buka project di VS Code.
    - Hapus isi `App.css` (biar kosong).
    - Hapus isi `index.css` (biar kosong).
    - Buka `App.jsx`, hapus semua isinya, ganti dengan:
    ```jsx
    function App() {
      return <h1>Nexa Store Frontend Siap! 🚀</h1>
    }
    export default App
    ```

5.  **Cek Browser**:
    Buka `http://localhost:5173`.
    Kalau muncul tulisan "Nexa Store Frontend Siap!", berarti fondasi mall digital kita sudah jadi.
