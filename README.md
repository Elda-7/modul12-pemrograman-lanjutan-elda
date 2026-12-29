# Modul Praktikum 12: Pewarisan di Python

Folder ini berisi contoh program untuk belajar **pewarisan (inheritance)** dalam pemrograman berorientasi objek Python. Materi utamanya adalah pewarisan bertingkat, pewarisan dari beberapa kelas, dan urutan pencarian metode.

README ini dibuat untuk membantu pemula memahami tujuan setiap contoh. Cara terbaik belajar adalah membaca satu file, menebak hasilnya, lalu menjalankannya.

## Tujuan pembelajaran

Setelah mencoba contoh-contoh di folder ini, kamu diharapkan memahami:

- Apa itu kelas induk dan kelas anak.
- Bagaimana kelas anak dapat menggunakan metode dari kelas induknya.
- Apa arti pewarisan dari lebih dari satu kelas.
- Bagaimana Python menentukan metode yang dipakai jika beberapa kelas memiliki nama metode yang sama.

## Istilah penting

- **Kelas (class)** adalah cetak biru untuk membuat objek.
- **Objek (object)** adalah sesuatu yang dibuat dari sebuah kelas.
- **Metode (method)** adalah fungsi yang ditulis di dalam kelas.
- **Pewarisan (inheritance)** memungkinkan kelas anak menggunakan metode atau data dari kelas induk.
- **MRO** (*Method Resolution Order*) adalah urutan kelas yang diperiksa Python saat mencari metode.

## Isi folder

| File | Yang dipelajari |
|---|---|
| `MultiLevelInheritancePadaPython.py` | Pewarisan bertingkat: kelas `C` mewarisi `B`, dan `B` mewarisi `A`. |
| `KonsepMultipleInheritance.py` | Satu kelas mewarisi dua kelas induk, yaitu `A` dan `B`. |
| `MethodResolutionOrder.py` | Cara melihat urutan pencarian metode menggunakan `D.mro()`. |
| `Latihan.py` | Contoh kelas `Penguin` yang mewarisi kemampuan dari `Bird` dan `Fish`. |
| `StudiKasus.py` | Contoh kelas `Application` yang memakai kemampuan `Logger` dan `Authenticator`. |
| `Tugas.py` | Contoh kelas `Smartphone` yang mewarisi kemampuan telepon dan komputer. |

## Persiapan

1. Pasang Python 3.
2. Buka terminal di folder ini.
3. Tidak perlu memasang paket tambahan; contoh-contohnya memakai fitur bawaan Python.

Untuk memeriksa apakah Python tersedia, jalankan:

```powershell
python --version
```

Jika perintah `python` tidak dikenali di Windows, coba:

```powershell
py --version
```

## Menjalankan contoh

Jalankan satu file pada satu waktu. Contohnya:

```powershell
python .\MultiLevelInheritancePadaPython.py
```

Atau jika menggunakan perintah `py`:

```powershell
py .\MultiLevelInheritancePadaPython.py
```

Ganti nama file pada perintah tersebut untuk mencoba contoh lainnya. Misalnya:

```powershell
python .\MethodResolutionOrder.py
```

## Penjelasan konsep dengan contoh

### Pewarisan bertingkat

Di `MultiLevelInheritancePadaPython.py`, `B` mewarisi `A`, lalu `C` mewarisi `B`. Karena itu, objek `C` dapat menggunakan metode dari `C`, `B`, dan `A`:

```text
C → B → A
```

Contohnya, `obj.method_a()` dapat dipanggil walaupun `method_a` ditulis di kelas `A`.

### Multiple inheritance

Di `KonsepMultipleInheritance.py`, deklarasi berikut berarti `C` mewarisi dua kelas:

```python
class C(A, B):
    pass
```

Objek `C` dapat menggunakan metode dari `A` dan `B`.

### MRO: urutan pencarian metode

Di `MethodResolutionOrder.py`, beberapa kelas memiliki metode bernama `greet`. Python menggunakan MRO untuk menentukan metode mana yang dicari lebih dulu. Pemanggilan `D.mro()` menampilkan urutannya. Karena `D` didefinisikan sebagai `class D(B, C)`, Python memeriksa `B` sebelum `C`.

### Contoh gabungan

- `Latihan.py`: `Penguin` mendapatkan metode bergerak dari `Animal`, terbang dari `Bird`, dan berenang dari `Fish`.
- `StudiKasus.py`: `Application` menggunakan metode untuk mencatat pesan dan memeriksa login dari dua kelas induk yang berbeda.
- `Tugas.py`: `Smartphone` mendapatkan kemampuan menyalakan perangkat, menelepon, dan membuka browser dari kelas-kelas induknya.

## Hal yang perlu diingat

- Urutan nama kelas induk pada deklarasi kelas dapat memengaruhi MRO.
- Jika metode dengan nama yang sama tersedia di beberapa kelas, Python memakai metode pertama yang ditemukan menurut MRO.
- Pewarisan berguna untuk menggunakan kembali perilaku, tetapi hierarki kelas sebaiknya tetap mudah dipahami.
- `StudiKasus.py` menggunakan nama pengguna dan kata sandi contoh yang ditulis langsung di dalam kode. Ini hanya untuk latihan, bukan cara aman menyimpan kata sandi pada aplikasi nyata.

## Saran belajar

1. Baca definisi kelas dan lihat kelas mana yang diwarisi.
2. Tebak metode yang akan dijalankan sebelum memanggilnya.
3. Jalankan file dan bandingkan hasilnya dengan tebakanmu.
4. Coba ubah urutan kelas induk atau isi metodenya, lalu jalankan lagi untuk melihat pengaruhnya.
