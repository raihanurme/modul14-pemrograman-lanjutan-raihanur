# Modul Praktikum 14: `@classmethod` dan `@staticmethod`

Selamat datang! Folder ini berisi contoh-contoh Python tentang **method di dalam class**. Panduan ini dibuat untuk membantu kamu memahami materi sedikit demi sedikit. Kamu tidak perlu menghafal semuanya sekaligus: baca konsepnya, jalankan contoh, lalu ubah kodenya dan amati hasilnya.

## Daftar isi

- [Persiapan dan cara menjalankan](#persiapan-dan-cara-menjalankan)
- [Dasar: class, object, dan method](#dasar-class-object-dan-method)
- [Tiga jenis method](#tiga-jenis-method)
- [Memilih jenis method](#memilih-jenis-method)
- [Penjelasan setiap file](#penjelasan-setiap-file)
- [Mengenal tugas perpustakaan](#mengenal-tugas-perpustakaan)
- [Kesalahan yang sering terjadi](#kesalahan-yang-sering-terjadi)
- [Urutan belajar dan latihan mandiri](#urutan-belajar-dan-latihan-mandiri)
- [Ringkasan](#ringkasan)

## Persiapan dan cara menjalankan

Kamu membutuhkan Python versi **3.6 atau lebih baru**. Modul ini tidak memerlukan paket tambahan.

1. Buka folder project ini di VS Code.
2. Buka terminal di VS Code melalui menu **Terminal > New Terminal**.
3. Pastikan terminal berada di folder yang berisi file seperti `ClassMethod.py`.
4. Jalankan salah satu contoh:

```powershell
py ClassMethod.py
```

Jika perintah `py` tidak tersedia, coba:

```powershell
python ClassMethod.py
```

Untuk menjalankan file lain, ganti nama file pada perintah. Contohnya:

```powershell
py Case_StaticMethod.py
```

Program `Latihan.py` dan `TUGAS2.py` meminta input melalui terminal. Ketik jawaban ketika program memintanya, lalu tekan **Enter**.

## Dasar: class, object, dan method

Sebelum membahas decorator, kenali tiga istilah ini:

- **Class** adalah cetak biru atau rancangan.
- **Object** adalah sesuatu yang dibuat berdasarkan class.
- **Method** adalah fungsi yang berada di dalam class.

Misalnya, class `Buku` adalah rancangan. Buku berjudul *Belajar Python* yang dibuat dari rancangan itu merupakan sebuah object.

```python
class Buku:
    def __init__(self, judul):
        self.judul = judul

    def tampilkan_judul(self):
        print(self.judul)

buku_saya = Buku("Belajar Python")
buku_saya.tampilkan_judul()
```

`__init__` dijalankan ketika object baru dibuat. Pada contoh tersebut:

- `Buku("Belajar Python")` membuat object baru.
- `self.judul = judul` menyimpan judul di object tersebut.
- `self` berarti object yang sedang digunakan.
- `buku_saya.tampilkan_judul()` memanggil method milik object itu.

`self` adalah nama yang umum dipakai di Python. Python mengirimkan object sebagai `self` secara otomatis, jadi kita tidak menulis `buku_saya.tampilkan_judul(buku_saya)`.

## Tiga jenis method

Perbedaan utamanya adalah **siapa yang diterima method secara otomatis**:

| Jenis method | Penerima otomatis | Biasanya dipakai untuk |
|---|---|---|
| Instance method | `self` (satu object) | Membaca atau mengubah data object itu |
| Class method | `cls` (class) | Membaca atau mengubah data bersama milik class |
| Static method | Tidak ada | Menjalankan perhitungan atau pemeriksaan yang tidak memerlukan object/class secara otomatis |

### 1. Instance method: bekerja dengan satu object

Instance method tidak memakai decorator. Parameter pertamanya biasanya `self`.

```python
class Buku:
    def __init__(self, judul):
        self.judul = judul

    def tampilkan_judul(self):
        return f"Judul: {self.judul}"

buku = Buku("Belajar Python")
print(buku.tampilkan_judul())
```

Method tersebut menggunakan `self.judul`, sehingga hasilnya bergantung pada object yang memanggilnya. Jika ada object buku lain dengan judul berbeda, method yang sama dapat menampilkan judul object tersebut.

### 2. Class method: bekerja dengan class

Tambahkan `@classmethod` tepat di atas method. Parameter pertamanya biasanya bernama `cls`, yang merujuk ke class.

```python
class Mahasiswa:
    jumlah = 0

    @classmethod
    def tampilkan_jumlah(cls):
        return cls.jumlah

print(Mahasiswa.tampilkan_jumlah())
```

`cls.jumlah` berarti “ambil nilai `jumlah` dari class ini”. Python mengirimkan class secara otomatis saat method dipanggil. Nama `cls` adalah kebiasaan seperti nama `self`; secara teknis, nama parameter itu dapat berbeda, tetapi sebaiknya ikuti kebiasaan tersebut.

Class method berguna untuk data bersama, misalnya jumlah object yang dibuat, pengaturan aplikasi, atau daftar buku milik perpustakaan.

### 3. Static method: fungsi bantuan di dalam class

Tambahkan `@staticmethod` di atas method. Static method tidak menerima `self` atau `cls` secara otomatis.

```python
class Kalkulator:
    @staticmethod
    def tambah(angka1, angka2):
        return angka1 + angka2

print(Kalkulator.tambah(5, 3))
```

Hasilnya `8`. Method ini tidak perlu mengetahui object kalkulator mana yang memanggilnya atau membaca data class. Angka-angka yang dibutuhkan diberikan sebagai parameter biasa.

> **Penting:** `@staticmethod` adalah jenis **method**. Itu tidak sama dengan variabel class yang kadang disebut “variabel statis” dalam materi pemrograman.

## Memilih jenis method

Tanyakan pada diri sendiri: “Data apa yang perlu dipakai method ini?”

1. Perlu data satu object, misalnya `self.judul` atau `self.gaji`? Gunakan **instance method**.
2. Perlu data yang dipakai bersama, misalnya `cls.jumlah_buku`? Gunakan **class method**.
3. Hanya perlu parameter yang diberikan dan tidak perlu data object/class? Gunakan **static method**.

Contoh sederhana:

| Kebutuhan | Pilihan | Contoh dalam modul |
|---|---|---|
| Menampilkan judul milik satu buku | Instance method | `Book` menyimpan `title`, `author`, dan `isbn` |
| Menambahkan buku ke daftar perpustakaan bersama | Class method | `Library.add_book()` |
| Memeriksa apakah teks ISBN berisi 13 angka | Static method | `Book.validate_isbn()` |
| Mengubah pengaturan debug bersama | Class method | `AppConfig.enable_debug_mode()` |
| Menghitung luas dari ukuran yang diberikan | Static method | Method di `GeometryCalculator` |

## Penjelasan setiap file

| File | Isi dan hal yang perlu diperhatikan |
|---|---|
| `ClassMethod.py` | Membuat dua object `Person`. Class method `get_count()` membaca jumlah object melalui `cls`. Hasil akhirnya `2`. |
| `CLS_PenggantiSelf.py` | Mengubah nilai bersama `species` dan membuat object baru dari class method `create_anonymous()`. Perhatikan perbedaan `cls` dengan `self`. |
| `StaticMethod.py` | Contoh static method `add(x, y)` yang menjumlahkan dua angka tanpa membutuhkan object. |
| `PerbedaanStaticMethod_MetodeBiasa.py` | Membandingkan instance method yang menerima `self` dengan static method yang tidak menerima object secara otomatis. |
| `ClassmethodVSStaticmethod.py` | Memperlihatkan bahwa class method dapat membaca `cls.value`, sementara static method pada contoh tidak membaca data class. |
| `Case_StaticMethod.py` | Memeriksa tahun kabisat dan menghitung jumlah hari pada bulan tertentu. Untuk contoh ini, masukkan bulan berupa angka `1` sampai `12`. |
| `Latihan.py` | Meminta jari-jari, panjang, dan lebar, lalu menghitung luas serta keliling lingkaran dan persegi panjang. Juga menghitung dan mereset jumlah perhitungan. |
| `StudiKasus.py` | Class method mengubah pengaturan bersama `debug_mode` dan `log_level`. |
| `Tugas.py` | Contoh perpustakaan dengan dua buku yang sudah dibuat di dalam kode; mencoba menambah, menampilkan, dan mencari buku. |
| `TUGAS2.py` | Versi perpustakaan dengan menu interaktif untuk menambah, mencari, dan menampilkan buku. |

### Contoh: tahun kabisat

Di `Case_StaticMethod.py`, tahun kabisat diperiksa dengan aturan:

- Tahun yang habis dibagi 400 adalah tahun kabisat.
- Tahun yang habis dibagi 100 tetapi tidak habis dibagi 400 bukan tahun kabisat.
- Selain itu, tahun yang habis dibagi 4 adalah tahun kabisat.

Contohnya, 2020 adalah tahun kabisat dan Februari pada tahun tersebut memiliki 29 hari. Coba bandingkan dengan tahun 2021.

### Contoh: penghitung kalkulasi

Di `Latihan.py`, class `GeometryCalculator` memiliki `calculation_count`. Setiap kali salah satu perhitungan dijalankan, nilainya bertambah satu. Class method membaca atau mengatur ulang penghitung tersebut.

Program meminta tiga input berurutan:

1. jari-jari lingkaran;
2. panjang persegi panjang;
3. lebar persegi panjang.

Masukkan angka seperti `5` atau `2.5`. Contoh ini belum memeriksa apakah nilai masukan negatif, jadi gunakan nilai positif saat mencobanya.

## Mengenal tugas perpustakaan

Kedua file tugas memakai class `Book` dan `Library`:

- `Book` mewakili **satu buku**. Judul, penulis, dan ISBN disimpan pada object buku masing-masing.
- `Library` menyimpan nama perpustakaan dan daftar buku yang dapat dipakai bersama.
- `Book.validate_isbn(isbn)` adalah static method karena hanya memeriksa teks ISBN yang diberikan.
- `Library.add_book(book)` adalah class method karena menambahkan buku ke daftar bersama milik class.
- `Library.display_books()` menggunakan class method untuk menampilkan daftar bersama.
- `Library.search_book(query)` adalah static method yang mencari berdasarkan bagian judul atau ISBN.

Pada `Tugas.py`, dua contoh buku sudah ditulis langsung di dalam kode. Pada `TUGAS2.py`, program menampilkan menu:

1. **Add Book** — masukkan judul, penulis, dan ISBN.
2. **Search Book** — cari menggunakan sebagian judul atau ISBN.
3. **Display Books** — tampilkan semua buku yang sudah ditambahkan.
4. **Exit** — keluar dari program.

Program meminta ISBN berisi 13 angka. Pemeriksaan di contoh ini hanya memeriksa panjang dan apakah semua karakternya angka; program **belum** memeriksa digit kontrol ISBN-13 menurut aturan resmi.

## Kesalahan yang sering terjadi

### Menulis `self` sebagai argumen saat memanggil method

Jangan menulis `obj.method(obj, nilai)`. Python sudah mengirimkan `obj` sebagai `self`.

```python
obj.method(nilai)  # Benar
```

### Memakai `self` di dalam static method

Static method tidak menerima object secara otomatis. Jika method memang perlu membaca data object, ubah menjadi instance method dan gunakan `self`.

### Memakai `cls` tanpa `@classmethod`

`cls` tidak dikirim otomatis pada method biasa. Tambahkan decorator `@classmethod` dan jadikan `cls` parameter pertama.

### Mengira static method dan class method itu sama

Class method menerima class melalui `cls`. Static method tidak menerima class maupun object secara otomatis. Pilih berdasarkan data yang diperlukan method.

## Urutan belajar dan latihan mandiri

1. Jalankan `StaticMethod.py`. Sebelum melihat hasil, tebak hasil penjumlahan.
2. Jalankan `PerbedaanStaticMethod_MetodeBiasa.py`. Amati bahwa instance method bekerja melalui object.
3. Buka `ClassMethod.py`. Tambahkan satu object `Person` lagi dan amati perubahan jumlahnya.
4. Jalankan `CLS_PenggantiSelf.py`. Perhatikan perubahan `species` dan object anonim yang dibuat.
5. Jalankan `Case_StaticMethod.py`. Coba tahun 2020, 2021, dan bulan Februari.
6. Jalankan `Latihan.py`. Coba nilai positif yang berbeda dan amati penghitung kalkulasinya.
7. Jalankan `StudiKasus.py`. Amati perubahan konfigurasi sebelum, selama, dan sesudah mode debug diaktifkan.
8. Jalankan `Tugas.py`, lalu `TUGAS2.py`. Bandingkan contoh dengan data yang sudah disiapkan dan versi yang meminta input.

Pertanyaan untuk mengecek pemahaman:

- Apa perbedaan `self` dan `cls`?
- Jenis method apa yang cocok untuk mengubah data bersama milik class?
- Mengapa pemeriksaan ISBN dapat menjadi static method?
- Apakah static method menerima object secara otomatis?
- Jika method harus membaca `self.title`, jenis method apa yang sebaiknya digunakan?

## Ringkasan

- **Instance method** menerima `self` dan bekerja dengan data satu object.
- **Class method** ditandai `@classmethod`, menerima `cls`, dan bekerja dengan class.
- **Static method** ditandai `@staticmethod` dan tidak menerima `self` atau `cls` secara otomatis.
- `self` berarti object, `cls` berarti class.
- Decorator membantu Python mengetahui jenis method yang kita buat.

Jangan hanya menghafal bentuk kodenya. Coba jalankan file, ubah nilai input, lalu jelaskan dengan kata-katamu sendiri data mana yang milik object dan mana yang dipakai bersama oleh class.
