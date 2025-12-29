# 04. Bagaimana Cara Kerjanya? (The Validation Pipeline) 🛤️

### Alur Request Masuk
1.  **Request Hits Server**: User kirim data POST.
2.  **Form Request Check**: Sebelum masuk Controller, Laravel mencegatnya.
    - Laravel: *"Hei Request, kamu mau kemana?"*
    - Request: *"Mau ke `ProductController@store`."*
    - Laravel: *"Eits, lapor dulu ke `StoreProductRequest`. Cek kelengkapan surat-surat!"*
3.  **Validation Logic**:
    - Apakah `name` ada? (Ada)
    - Apakah `price` angka? (Iya)
    - Apakah `stock` > 0? (Iya)
4.  **Result**:
    - **LULUS**: Silakan lanjut ke Controller.
    - **GAGAL**: STOP! Laravel langsung lempar balik ke user dengan pesan error (JSON 422).

Controller bahkan **TIDAK PERLU TAHU** kalau ada request gagal.
Controller cuma menerima request bersih.

### Code Structure
```php
public function rules()
{
    return [
        'name' => 'required|min:3',
        'price' => 'required|numeric',
    ];
}
```
Cukup definisikan rules, sisanya magic Laravel.
