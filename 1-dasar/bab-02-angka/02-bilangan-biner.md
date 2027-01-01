# 2.2 Bilangan Biner

Kita menghitung dengan 10 angka: 0 sampai 9. Mungkin karena jari kita ada 10.

Komputer hanya punya 2 angka: 0 dan 1. Cara menulis angka ini disebut **biner**.

## Bayangkan kartu bernilai

Ada 8 kartu, dan setiap kartu punya nilai. Nilainya selalu dua kali kartu di kanannya:

| 128&emsp;&emsp; | 64&emsp;&emsp; | 32&emsp;&emsp; | 16&emsp;&emsp; | 8&emsp;&emsp; | 4&emsp;&emsp; | 2&emsp;&emsp; | 1 |
|:---|:---|:---|:---|:---|:---|:---|:---|

- `1` artinya kartunya **dibuka**, jadi dihitung.
- `0` artinya kartunya **ditutup**, jadi tidak dihitung.

## Membaca biner

Jumlahkan kartu yang dibuka. Contoh `00000101`:

| Kartu&emsp;&emsp; | 128&emsp;&emsp; | 64&emsp;&emsp; | 32&emsp;&emsp; | 16&emsp;&emsp; | 8&emsp;&emsp; | 4&emsp;&emsp; | 2&emsp;&emsp; | 1 |
|:---|:---|:---|:---|:---|:---|:---|:---|:---|
| Bit | 0 | 0 | 0 | 0 | 0 | **1** | 0 | **1** |

Yang dibuka: 4 dan 1. Jadi 4 + 1 = **5**.

## Menulis biner

Mulai dari kartu terbesar, lalu tanya: **"muat tidak?"**

Contoh 13. Kartu 128, 64, 32, dan 16 terlalu besar, jadi semuanya 0. Lalu:

| Kartu&emsp;&emsp; | Angka sekarang&emsp;&emsp; | Muat?&emsp;&emsp; | Bit&emsp;&emsp; | Sisa |
|:---|:---|:---|:---|:---|
| 8 | 13 | ya | 1 | 5 |
| 4 | 5 | ya | 1 | 1 |
| 2 | 1 | tidak | 0 | 1 |
| 1 | 1 | ya | 1 | 0 |

Hasilnya `00001101`.

## Angka terbesar di 1 byte

Semua kartu dibuka: 128 + 64 + 32 + 16 + 8 + 4 + 2 + 1 = **255**.

Jadi 1 byte bisa menyimpan 0 sampai 255.

## Yang perlu diingat

- Nilai kartu: 128, 64, 32, 16, 8, 4, 2, 1.
- Membaca: jumlahkan yang 1.
- Menulis: mulai dari yang terbesar, tanya "muat tidak?"

## Definisi (untuk interview)

- **Bilangan biner** (*binary*) adalah sistem bilangan berbasis 2 yang hanya memakai angka 0 dan 1. Nilai setiap posisi adalah pangkat dari 2.
  - *English:* **Binary** is a base-2 number system that uses only the digits 0 and 1. Each position represents a power of 2.

---

[Sebelumnya](01-bit-dan-byte.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](03-bilangan-minus.md)
