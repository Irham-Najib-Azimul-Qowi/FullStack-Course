# 04. Bedah Rumah: Struktur Folder Laravel 📂

Saat pertama buka folder Laravel di VS Code, kamu akan kaget.
*"Gila! Banyak banget foldernya! Di PHP Native cuma satu file index.php."*

Tenang. Kamu tidak perlu hafal semua.
Hanya 3 folder penting yang perlu kamu tahu di awal:

### 1. `routes` (Resepsionis) 📞
Di sini pintunya.
Semua request dari browser masuk sini dulu.
File penting: `routes/web.php`.
Di sini kita atur: *"Kalau user minta /produk, arahkan ke mana?"*

### 2. `app` (Dapur / Otak) 🧠
Di sini tempat logika utamanya.
Nanti kita akan sering main di folder `app/Http/Controllers`.
Di sinilah koki memasak data.

### 3. `resources` (Dekorasi) 🎨
Di sini tempat tampilan (View).
File penting: `resources/views`.
Di sinilah file HTML (Blade) kita simpan. Kita tidak taruh HTML di luar, tapi di dalam "gudang dekorasi" ini.

---

### Folder Lain (Sekilas Saja)
- `database`: Tempat skema database (blueprint tabel).
- `public`: Tempat file aset (Gambar, CSS, JS) yang boleh diakses publik.
- `vendor`: Gudang bahan bangunan yang didownload Composer. JANGAN PERNAH UBAH ISI FOLDER INI.
- `.env`: (Ada di paling bawah). Ini brankas rahasia. Tempat simpan password database.

Fokus saja ke **Routes -> Controller -> Views** dulu.
Itu segitiga emas Laravel.
