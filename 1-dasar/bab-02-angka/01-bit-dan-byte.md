# 2.1 Bit dan Byte

## Kenapa hanya 0 dan 1?

Komputer bekerja dengan **listrik**. Cara paling mudah memakai listrik adalah seperti lampu:

| Lampu&emsp;&emsp; | Ditulis |
|:---|:---|
| mati | 0 |
| nyala | 1 |

Kenapa tidak 10 tingkat terang? Karena sulit dibedakan. Lampu "agak terang" dan "lumayan terang" mudah tertukar. Mati dan nyala hampir tidak mungkin tertukar.

Satu lampu ini namanya **bit**. Isinya 0 atau 1.

## Lebih banyak lampu, lebih banyak pola

Satu lampu hanya punya 2 pola. Kalau ditambah satu lampu lagi, polanya menjadi dua kali lipat:

| Jumlah lampu&emsp;&emsp; | Jumlah pola&emsp;&emsp; | Polanya |
|:---|:---|:---|
| 1 | 2 | 0, 1 |
| 2 | 4 | 00, 01, 10, 11 |
| 3 | 8 | 000 sampai 111 |
| 8 | 256 | 00000000 sampai 11111111 |

## Byte

**8 bit = 1 byte.** Seperti 12 buah = 1 lusin. Hanya nama untuk satu kelompok.

## Pola artinya apa?

Tergantung **kesepakatan**. Seperti lampu lalu lintas: merah berarti berhenti karena semua orang sepakat begitu.

Pola `01000001` bisa berarti angka 65, bisa juga huruf A. Komputer harus diberi tahu cara membacanya.

## Yang perlu diingat

- Bit = satu lampu, 0 atau 1.
- Byte = 8 bit, punya 256 pola.
- Pola baru punya arti kalau ada kesepakatan.

## Definisi (untuk interview)

- **Bit** (*binary digit*) adalah satuan informasi terkecil di komputer, bernilai 0 atau 1.
  - *English:* A **bit** (binary digit) is the smallest unit of information in a computer, with a value of 0 or 1.
- **Byte** adalah kelompok 8 bit, dan umumnya menjadi satuan terkecil memori yang punya address sendiri.
  - *English:* A **byte** is a group of 8 bits, and is usually the smallest addressable unit of memory.

---

[Sebelumnya](../bab-01-mengenal-komputer/08-file-dan-folder.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](02-bilangan-biner.md)
