# 25.5 ECC dan Rowhammer

> **Ibaratnya:** ECC seperti menambahkan angka pemeriksa di belakang nomor rekening. Kalau ada yang salah, langsung ketahuan.

Bit di RAM bisa berubah sendiri, misalnya karena radiasi atau chip yang melemah. Namanya **bit flip**.

## Parity: tahu ada yang salah

Tambahkan satu bit supaya jumlah angka 1 selalu genap:

| Data&emsp;&emsp; | Bit tambahan&emsp;&emsp; | Jumlah 1 |
|:---|:---|:---|
| `1011` | 1 | 4 |
| `1001` | 0 | 2 |

Kalau satu bit berubah, jumlahnya menjadi ganjil. Ketahuan salah, tetapi tidak tahu yang mana.

## ECC: bisa memperbaiki

Dengan beberapa bit tambahan, letak kesalahannya bisa dihitung, lalu dibalik lagi. Umumnya memakai 8 bit tambahan untuk 64 bit data. Satu bit salah bisa diperbaiki, dua bit salah bisa dideteksi.

Dipakai di server, karena di sana satu bit salah bisa merusak data penting.

## Rowhammer

Sel RAM sangat rapat. Kalau satu baris dibuka **berulang kali dengan sangat cepat**, muatan di baris **sebelahnya** bisa bocor dan bit-nya berubah.

Ini berbahaya: isi memori yang tidak boleh kamu tulis bisa berubah tanpa pernah kamu sentuh. Pencegahannya antara lain refresh tambahan untuk baris tetangga dan ECC, walaupun keduanya tidak sempurna.

## Yang perlu diingat

- ECC memperbaiki satu bit yang salah.
- Rowhammer membuktikan bahwa jarak fisik di chip juga penting.

## Definisi (untuk interview)

- **ECC memory** (*Error-Correcting Code*) adalah memori dengan bit tambahan untuk mendeteksi dan memperbaiki kesalahan data, umumnya memperbaiki satu bit dan mendeteksi dua bit.
  - *English:* **ECC memory** (Error-Correcting Code) is memory with extra bits for detecting and correcting data errors, typically correcting one-bit errors and detecting two-bit errors.
- **Rowhammer** adalah kelemahan DRAM ketika akses berulang pada satu baris dapat membalik bit di baris yang berdekatan.
  - *English:* **Rowhammer** is a DRAM vulnerability in which repeatedly accessing one row can flip bits in nearby rows.

---

[Sebelumnya](04-memory-mapped-file.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](06-buffer-overflow-dep-aslr.md)
