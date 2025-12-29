# 01. Cerita Masalah Nyata 😫

## Mimpi Buruk "Spaghetti Code" JavaScript

Zaman dulu (sebelum 2015), coding JS itu penuh penderitaan.

### Masalah 1: `var` yang Serakah
Dulu kita pakai `var` untuk bikin variabel.
Masalahnya, `var` itu sering "bocor".
Kamu bikin variabel `i` di dalam looping, eh ternyata variabel `i` di luar looping ikut berubah.
Bug ini susah banget dilacak.

### Masalah 2: Callback Hell 🕸️
Kamu mau ambil data dari 3 API berurutan.
Kodenya jadi menjorok ke kanan terus seperti "Hadoken" (segitiga).
```javascript
ambilData1(function(hasil1) {
    ambilData2(hasil1, function(hasil2) {
        ambilData3(hasil2, function(hasil3) {
            // Pusing bacanya!
        });
    });
});
```
Ini disebut **Callback Hell**. Kode jadi jelek dan susah dimaintenance.

### Masalah 3: Code Verbose (Bertele-tele)
Mau gabungin string aja ribet:
`var sapaan = "Halo " + nama + ", selamat datang di " + kota + "!";`
Banyak tanda kutip dan plus bikin mata sakit.

---

## Solusi: ES6 Revolution ✨

Tahun 2015, JavaScript merilis update besar bernama **ES6** (ECMAScript 2015).
Mereka memperbaiki SEMUANYA.
- `var` diganti `let/const` yang aman.
- `Callback` diganti `Promise/Async Await` yang rapi.
- Gabung string jadi gampang pakai Backtick `` `Halo ${nama}` ``.

Inilah standar coding zaman now. Kalau kamu masih pakai cara lama, kamu dianggap "Dinosaurus".
