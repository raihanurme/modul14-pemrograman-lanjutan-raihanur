# Modul Praktikum 14 — `@classmethod` dan `@staticmethod`

Folder ini berisi contoh program Python untuk membantu memahami tiga jenis method di dalam class: **instance method**, **class method**, dan **static method**. Tidak perlu langsung menghafal istilahnya. Perhatikan saja informasi apa yang dibutuhkan oleh setiap method.

## Persiapan

- Pasang Python 3.6 atau versi yang lebih baru.
- Tidak perlu memasang paket tambahan.
- Buka terminal di folder `Modul14_Raihanur`.

Jalankan sebuah contoh dengan:

```powershell
py ClassMethod.py
```

Jika perintah `py` tidak tersedia, gunakan:

```powershell
python ClassMethod.py
```

Ganti `ClassMethod.py` dengan nama file lain yang ingin dicoba. Beberapa program meminta masukan atau menampilkan menu di terminal.

## Apa itu class, object, dan method?

- **Class** adalah cetak biru untuk membuat object.
- **Object** adalah sesuatu yang dibuat dari class.
- **Method** adalah fungsi yang ditulis di dalam class.

Misalnya, class `Buku` dapat menjadi cetak biru, sedangkan sebuah buku dengan judul dan penulis tertentu adalah object-nya.

## Tiga jenis method

| Jenis method | Yang diterima otomatis | Cocok digunakan ketika… |
|---|---|---|
| Instance method | `self`, yaitu object yang memanggilnya | Method perlu membaca atau mengubah data satu object |
| Class method (`@classmethod`) | `cls`, yaitu class | Method perlu membaca atau mengubah data bersama milik class |
| Static method (`@staticmethod`) | Tidak menerima `self` atau `cls` otomatis | Method adalah fungsi bantuan yang berkaitan dengan class, tetapi tidak perlu data object atau class |

### Instance method

`self` menunjuk ke object tertentu. Jika setiap object punya nama sendiri, method dapat memakai `self.nama` untuk membaca nama object tersebut.

```python
class Orang:
    def __init__(self, nama):
        self.nama = nama

    def sapa(self):
        return f"Halo, saya {self.nama}"
```

### Class method

Gunakan `@classmethod` sebelum method. Parameter pertamanya biasanya bernama `cls`. Melalui `cls`, method dapat memakai atau mengubah nilai yang berlaku pada class.

```python
class Orang:
    jumlah = 0

    @classmethod
    def lihat_jumlah(cls):
        return cls.jumlah
```

`cls` adalah kebiasaan penamaan seperti `self`; Python mengirimkan class secara otomatis saat method dipanggil.

### Static method

Gunakan `@staticmethod` jika sebuah fungsi berhubungan dengan class, tetapi tidak membutuhkan object maupun data class. Semua informasi yang dibutuhkannya diberikan sebagai parameter biasa.

```python
class Matematika:
    @staticmethod
    def tambah(a, b):
        return a + b
```

Static method tidak mendapatkan `self` atau `cls` secara otomatis.

## Contoh-contoh dalam folder ini

| File | Yang dipelajari |
|---|---|
| `ClassMethod.py` | Menggunakan class method untuk membaca jumlah object yang sudah dibuat. |
| `CLS_PenggantiSelf.py` | Mengubah data class dan membuat object dari class method. |
| `StaticMethod.py` | Contoh fungsi penjumlahan sederhana sebagai static method. |
| `PerbedaanStaticMethod_MetodeBiasa.py` | Membandingkan instance method dengan static method. |
| `ClassmethodVSStaticmethod.py` | Melihat perbedaan class method dan static method. |
| `Case_StaticMethod.py` | Memeriksa tahun kabisat dan jumlah hari pada bulan tertentu. |
| `Latihan.py` | Menghitung luas serta keliling lingkaran dan persegi panjang; program meminta angka dari pengguna. |
| `StudiKasus.py` | Mengubah pengaturan bersama seperti mode debug dan tingkat log menggunakan class method. |
| `Tugas.py` | Contoh perpustakaan dengan beberapa buku dan pencarian buku. |
| `TUGAS2.py` | Versi perpustakaan yang dijalankan melalui menu interaktif. |

Pada contoh perpustakaan, `Book` menyimpan judul, penulis, dan ISBN untuk tiap object buku. Fungsi `validate_isbn` adalah static method karena hanya memeriksa teks ISBN yang diberikan. Pemeriksaannya sederhana: memastikan ISBN terdiri dari 13 angka. Class `Library` memakai class method untuk mengelola daftar buku bersama.

## Urutan belajar yang disarankan

1. Jalankan `PerbedaanStaticMethod_MetodeBiasa.py`.
2. Baca `ClassMethod.py`, lalu perhatikan bagaimana nilai `jumlah` diakses melalui `cls`.
3. Jalankan `Case_StaticMethod.py` dan ubah angka tahun atau bulan.
4. Coba `Latihan.py` dengan beberapa nilai masukan.
5. Jalankan `TUGAS2.py`, tambahkan buku, cari buku, dan tampilkan daftar buku.

## Ringkasan

- Pakai **instance method** jika method bekerja dengan data milik satu object (`self`).
- Pakai **class method** jika method bekerja dengan data bersama milik class (`cls`).
- Pakai **static method** jika method tidak membutuhkan object atau class secara otomatis.

Cara cepat mengingatnya: **`self` = object, `cls` = class, static = tidak menerima keduanya secara otomatis.**
