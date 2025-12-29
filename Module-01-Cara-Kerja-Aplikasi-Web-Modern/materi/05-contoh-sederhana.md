# 05. Contoh Sederhana: McDonald's Drive-Thru 🍔

Untuk memahami **Client-Server & API**, bayangkan kamu di Drive-Thru McDonald's.

### 1. The Client (Kamu di Mobil) 🚗
- Kamu adalah **Frontend**.
- Kamu melihat papan menu (Tampilan UI).
- Kamu menekan tombol speaker untuk bicara.
- Kamu bilang: *"Minta Paket Panas 1, minumnya Cola."* (Ini **REQUEST**).

### 2. The API (Speaker & Kasir) 🎤
- Speaker itu adalah **API Endpoint**. Titik di mana kamu boleh bicara.
- Kalau kamu teriak pesanan di tembok belakang gedung, tidak ada yang dengar. Kamu harus lewat speaker (API).
- Pelayan di speaker mencatat pesananmu ke komputer.

### 3. The Backend (Dapur) 👨‍🍳
- Pesanan muncul di layar dapur.
- Koki melihat: "Paket Panas 1".
- Koki mengambil ayam, mengambil nasi, menuang cola. (Ini **LOGIC & PROCESSING**).
- Koki menaruh makanan di nampan.

### 4. The Response (Jendela Penyerahan) 🛍️
- Pelayan memberikan kantong plastik berisi makanan kepadamu.
- Kamu menerima makanan itu. (Ini **RESPONSE**).

---

### Apa yang kita pelajari dari sini?

1.  **Kamu tidak perlu masuk dapur.** Kamu tidak perlu tahu cara menggoreng ayam. Kamu cuma perlu tahu cara "Minta".
2.  **Kalau ayam habis (Error), pelayan akan bilang.** "Maaf kak, ayam habis." (Ini **Error Response 404**).
3.  **Standarisasi.** Cara pesan di McD Jakarta sama dengan di McD Surabaya. API juga begitu, standarnya sama (REST API).

Web itu sama persis seperti Drive-Thru.
Browser pesan -> Server masak -> Server kirim hasil -> Browser makan (tampilkan).
