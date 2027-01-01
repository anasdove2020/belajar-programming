# 3. Bilangan Minus

Bit hanya 0 dan 1, tidak ada tanda minus. Lalu bagaimana menyimpan -5?

## Caranya: bit paling kiri bernilai minus

Cara ini bernama **two's complement**. Untuk 1 byte, nilai posisinya menjadi:

```
-128   64   32   16   8   4   2   1
```

Hanya bit paling kiri yang berubah, dari 128 menjadi **-128**. Cara menghitungnya tetap sama: jumlahkan yang menyala.

## Contoh

```
Pola     | Hitungan                          | Nilai
---------|-----------------------------------|------
00000101 | 4 + 1                             | 5
11111011 | -128 + 64 + 32 + 16 + 8 + 2 + 1   | -5
11111111 | -128 + 127                        | -1
10000000 | -128                              | -128
01111111 | 64 + 32 + 16 + 8 + 4 + 2 + 1      | 127
```

Kalau bit paling kiri 1, angkanya pasti minus.

## Batasnya

```
Cara membaca            | Terkecil | Terbesar
------------------------|----------|---------
Tanpa minus (byte)      | 0        | 255
Dengan minus (sbyte)    | -128     | 127
```

Jumlah polanya sama-sama 256. Di `sbyte`, separuhnya dipakai untuk angka minus.

## Yang perlu diingat

- Pada bilangan bulat, bit paling kiri **bernilai** minus.
- Pada `float`, `double`, dan `decimal`, bit tanda **hanya penanda**, tidak ikut dijumlahkan.

---

[Sebelumnya](02-bilangan-biner.md) | [Daftar isi](daftar-isi.md) | [Berikutnya](04-heksadesimal.md)
