# 03. Kenapa Harus Pakai "IF" (Logika Percabangan)? 🤔

## Hidup adalah Pilihan

Apa yang membuat manusia cerdas? **Kemampuan Mengambil Keputusan.**
- "Kalau hujan, bawa payung."
- "Kalau cerah, pakai topi."

Komputer awalnya bodoh. Dia cuma jalan lurus dari atas ke bawah.
**IF-ELSE** adalah cara kita mengajari komputer untuk **BELOK**.

---

## Struktur Logika Dasar

```php
if (KONDISI) {
    // Lakukan INI jika kondisi BENAR
} else {
    // Lakukan ITU jika kondisi SALAH
}
```

### Studi Kasus: Tombol Login
Di Nexa Store, kita punya tombol "Masuk Admin".

1.  **If** (Apakah user punya status = 'admin'?)
    - **True**: Tampilkan tombol "Halaman Admin".
2.  **Else** (Bukan admin?)
    - **False**: Tampilkan tombol "Selamat Belanja".

Tanpa If-Else, semua user (termasuk hacker) bisa melihat tombol Admin. Bahaya kan?

---

## Operator Pembanding (Alat Ukur)

Untuk membuat kondisi, kita butuh alat ukur:
- `==` : Apakah sama? (`$role == 'admin'`)
- `!=` : Apakah beda? (`$role != 'guest'`)
- `>` : Apakah lebih besar? (`$totalBelanja > 50000`)
- `<` : Apakah lebih kecil? (`$stok < 5`)
- `>=` : Lebih besar sama dengan.
- `<=` : Lebih kecil sama dengan.

### Logic Gate (Gerbang Logika)
Kadang syaratnya ada dua:
- `&&` (DAN): Dua-duanya harus benar. (Admin && Aktif).
- `||` (ATAU): Salah satu benar boleh. (Bayar pakai OVO || Gopay).

Inilah fondasi dari semua kecerdasan buatan. AI tercanggih pun dasarnya adalah ribuan `IF` yang bertumpuk.
