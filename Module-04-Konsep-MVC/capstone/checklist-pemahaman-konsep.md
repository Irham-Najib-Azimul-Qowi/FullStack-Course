# Capstone Modul 4: Struktur Rumah Nexa Store

## Checklist Pemahaman Konsep 📋

Sebelum lanjut ke Modul 5 (Database), pastikan kamu sudah "Khatam" soal pembagian tugas MVC.

- [ ] **Controller**: Saya paham bahwa Controller itu BOCORAN. Dia cuma nyuruh, tidak kerja kasar.
- [ ] **View**: Saya paham bahwa View itu WAJAH. Dia cuma nampilin data yang dikasih Controller.
- [ ] **Route**: Saya paham bahwa Route itu RESEPSIONIS. Dia cuma ngarahin tamu ke Controller.
- [ ] **Array Passing**: Saya bisa mengirim variable `$nama` dari Controller ke View dan menampilkannya pakai `{{ $nama }}`.

## Progress Project Nexa Store
Cek folder projectmu. Harusnya sekarang sudah ada:
- `ProductController.php`
- Folder `resources/views/products`.
- Route `/products` di `web.php`.

## Next Level: The Real Data 🗄️
Array `$products` yang kita tulis manual tadi itu "Data Palsu".
Kalau kita restart server, datanya hilang/reset.

Di Modul 5, kita akan membangun **GUDANG (Database)**.
Kita akan install MySQL, membuat Tabel, dan membuat data itu PERMANEN.

Siapkan XAMPP-mu. Pastikan MySQL sudah start! 🟢
