# 1. Bit dan Byte

## Bit

Komputer dibuat dari rangkaian listrik. Bayangkan sebuah lampu yang hanya punya dua keadaan:

```
mati   = 0
nyala  = 1
```

Satu lampu ini disebut **bit**. Bit adalah satuan informasi terkecil di komputer.

## Pola bit

Satu bit hanya bisa membedakan 2 hal. Kalau bit-nya ditambah, jumlah polanya menjadi dua kali lipat:

```
Jumlah bit | Jumlah pola | Contoh pola
-----------|-------------|---------------
1          | 2           | 0, 1
2          | 4           | 00, 01, 10, 11
3          | 8           | 000 sampai 111
8          | 256         | 00000000 sampai 11111111
```

Rumusnya: **n bit = 2 pangkat n pola**.

## Pola tidak punya arti sendiri

Pola baru punya arti kalau ada **kesepakatan**. Contohnya `01000001` bisa berarti angka 65 atau huruf A, tergantung cara membacanya.

## Byte

**1 byte = 8 bit.** Kalikan 8 untuk mengubah byte ke bit:

```
Byte | Bit
-----|----
1    | 8
2    | 16
4    | 32
8    | 64
16   | 128
```

## Yang perlu diingat

- Bit = satu lampu, isinya 0 atau 1.
- Byte = 8 bit, punya 256 pola.
- Arti sebuah pola tergantung kesepakatan cara membacanya.

---

[Daftar isi](daftar-isi.md) | [Berikutnya](02-bilangan-biner.md)
