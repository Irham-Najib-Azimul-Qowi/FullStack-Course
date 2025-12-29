# 06. Contoh Real Dunia Kerja: Interview Simulator 🎤

Siapkan jawaban ini. Ini bocoran pertanyaan wajib.

### Q: "Ceritakan tantangan terberat saat bikin Nexa Store?"
**Jawaban Salah**: "Hmm, susah pas error merah-merah Mas."

**Jawaban Benar (Senior Vibe)**:
"Tantangan terbesar adalah saat menangani performa listing produk.
Awalnya saya pakai query biasa, tapi ternyata terjadi **N+1 Problem** yang membuat database terbebani 100 query per request.
Saya selesaikan dengan teknik **Eager Loading** (`with()`) di Laravel, sehingga query turun jadi cuma 2.
Saya juga tambah **Pagination** di React biar browser user gak hang."

### Q: "Kenapa pilih React pisah sama Laravel? Kenapa gak Blade aja?"
**Jawaban Benar**:
"Saya ingin memisahkan Frontend dan Backend (Decoupled Architecture).
Dengan begini, Backend Laravel ini nantinya bisa dipakai juga oleh Tim Mobile Apps (Android/iOS) tanpa perlu coding ulang API-nya. Scalability-nya lebih bagus."

### Q: "Gimana cara kamu handle Security?"
**Jawaban Benar**:
"Saya menerapkan **Server-Side Validation** menggunakan Form Request class untuk memastikan data bersih. Saya juga pakai **Sanctum** untuk token-based auth, dan memastikan CORS policy dikonfigurasi dengan ketat di production."

Jawab dengan istilah teknis yang tepat. Itu kuncinya.
