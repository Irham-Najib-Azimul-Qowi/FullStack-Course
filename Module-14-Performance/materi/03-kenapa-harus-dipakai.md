# 03. Kenapa Harus Dipakai? (Scalability) 📈

### 1. Hemat Biaya Server 💸
Website yang efisien butuh spek server lebih rendah.
Kalau kodemu buruk (N+1), kamu butuh server mahal buat ngangkat traffic sedikit aja.
Optimasi kode = Hemat uang bos.

### 2. User Experience di HP Kentang 📱
Kalau kamu kirim JSON isi 10.000 data ke HP Android murah, aplikasi bakal nge-lag parah saat scrolling.
Dengan **Pagination**, HP cuma merender 10 item. Ringan, smooth, user senang.

### 3. Persiapan Viral 🚀
Bayangkan tokomu tiba-tiba viral di TikTok.
Traffic melonjak 100x lipat.
- Kode N+1: Database down dalam 5 menit.
- Kode Eager Load: Database santai melayani ribuan user.

Optimasi performa adalah perbedaan antara "Aplikasi Sekolah" dan "Aplikasi Enterprise".
