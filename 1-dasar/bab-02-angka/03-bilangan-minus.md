# 2.3 Bilangan Minus

Bit hanya 0 dan 1. Tidak ada tanda minus. Lalu bagaimana menyimpan -5?

## Caranya: kartu paling kiri dibuat minus

| **-128**&emsp;&emsp; | 64&emsp;&emsp; | 32&emsp;&emsp; | 16&emsp;&emsp; | 8&emsp;&emsp; | 4&emsp;&emsp; | 2&emsp;&emsp; | 1 |
|:---|:---|:---|:---|:---|:---|:---|:---|

Hanya kartu paling kiri yang berubah. Cara membacanya tetap sama: jumlahkan yang dibuka.

## Contoh: -5

Bayangkan kamu **berutang 128**, lalu membayar sedikit demi sedikit:

| Kartu&emsp;&emsp; | -128&emsp;&emsp; | 64&emsp;&emsp; | 32&emsp;&emsp; | 16&emsp;&emsp; | 8&emsp;&emsp; | 4&emsp;&emsp; | 2&emsp;&emsp; | 1 |
|:---|:---|:---|:---|:---|:---|:---|:---|:---|
| Bit | 1 | 1 | 1 | 1 | 1 | 0 | 1 | 1 |

Dibayar 64 + 32 + 16 + 8 + 2 + 1 = 123. Utangnya tinggal 5, jadi nilainya **-5**.

## Contoh lain

| Pola&emsp;&emsp; | Hitungannya&emsp;&emsp; | Nilai |
|:---|:---|:---|
| `00000101` | 4 + 1 | 5 |
| `11111111` | -128 + 127 | -1 |
| `10000000` | -128 | -128 |
| `01111111` | 64 + 32 + 16 + 8 + 4 + 2 + 1 | 127 |

Kalau bit paling kiri 1, angkanya pasti minus.

## Batasnya

| Cara membaca&emsp;&emsp; | Terkecil&emsp;&emsp; | Terbesar |
|:---|:---|:---|
| tanpa minus | 0 | 255 |
| dengan minus | -128 | 127 |

Jumlah polanya tetap 256. Separuhnya dipakai untuk angka minus.

Cara ini bernama **two's complement**.

## Yang perlu diingat

- Pada bilangan bulat, kartu paling kiri bernilai minus.
- Yang lain tetap sama.

## Definisi (untuk interview)

- **Two's complement** adalah cara standar menyimpan bilangan bulat bertanda dalam biner, dengan bit paling kiri bernilai negatif. Kelebihannya, rangkaian penjumlahan yang sama bisa dipakai untuk bilangan positif dan negatif.
  - *English:* **Two's complement** is the standard way to represent signed integers in binary, where the leftmost bit has a negative weight. Its advantage is that the same addition circuit works for both positive and negative numbers.

---

[Sebelumnya](02-bilangan-biner.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](04-heksadesimal.md)
