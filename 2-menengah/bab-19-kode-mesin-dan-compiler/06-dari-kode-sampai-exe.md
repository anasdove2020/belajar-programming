# 19.6 Dari Kode Sampai Menjadi `.exe`

> **Ibaratnya:** Membuat buku bersama. Setiap orang menulis satu bab, lalu ada yang menjilid dan membuat daftar isinya.

Program besar terdiri dari banyak file dan memakai kode buatan orang lain. Bagaimana menggabungkannya?

## Library

**Library** adalah kumpulan kode siap pakai. `Console.WriteLine` bukan buatanmu, melainkan dari library .NET.

## Menggabungkan: linking

| Cara&emsp;&emsp; | Artinya&emsp;&emsp; | Akibatnya |
|:---|:---|:---|
| **Static** | kode library disalin ke dalam program | file besar, tetapi mandiri |
| **Dynamic** | program hanya mencatat nama library | file kecil, tetapi library harus tersedia |

Di Windows, library seperti itu biasanya berupa file `.dll`. C# umumnya memakai cara dynamic. Kalau `.dll`-nya hilang, program gagal berjalan walaupun kodenya benar.

## Apa isi file `.exe`?

| Bagian&emsp;&emsp; | Isinya |
|:---|:---|
| Header | penanda jenis file, dan di mana perintah pertama |
| Kode | perintah |
| Data | tulisan dan angka tetap |
| Daftar library | `.dll` yang dibutuhkan |

Saat diklik, sistem operasi membaca header, menyalin isinya ke memori, menyiapkan library, lalu mengisi program counter dengan address perintah pertama. Bagian sistem operasi yang mengerjakannya bernama **loader**.

## Yang perlu diingat

- Linking = menyambungkan kode dari banyak tempat.
- Loader = yang memasukkan program ke memori.

## Definisi (untuk interview)

- **Linker** adalah program yang menggabungkan file hasil kompilasi dan library menjadi satu program.
  - *English:* A **linker** is a program that combines compiled files and libraries into a single program.
- **Loader** adalah bagian sistem operasi yang memuat program ke memori dan menyiapkannya untuk dijalankan.
  - *English:* A **loader** is the part of the operating system that loads a program into memory and prepares it to run.

---

[Sebelumnya](05-il-dan-jit.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](../bab-20-ram-lebih-dalam/01-sel-memori-dan-refresh.md)
