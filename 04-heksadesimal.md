# 4. Heksadesimal

Biner panjang dan melelahkan dibaca. **Heksadesimal** (hex) adalah cara menulisnya dengan lebih pendek.

## 16 simbol

Hex memakai 16 simbol: 0 sampai 9, lalu A sampai F.

```
Hex | Desimal | Biner      Hex | Desimal | Biner
----|---------|------      ----|---------|------
0   | 0       | 0000       8   | 8       | 1000
1   | 1       | 0001       9   | 9       | 1001
2   | 2       | 0010       A   | 10      | 1010
3   | 3       | 0011       B   | 11      | 1011
4   | 4       | 0100       C   | 12      | 1100
5   | 5       | 0101       D   | 13      | 1101
6   | 6       | 0110       E   | 14      | 1110
7   | 7       | 0111       F   | 15      | 1111
```

**1 simbol hex = 4 bit**, jadi 1 byte selalu bisa ditulis dengan 2 simbol.

## Biner ke hex

Potong per 4 bit, lalu ganti setiap potongan:

```
01000001  ->  0100 0001  ->  4 1  ->  0x41
```

Tanda `0x` di depan hanya memberi tahu pembaca bahwa ini hex.

## Hex ke biner

Ganti setiap simbol dengan 4 bit:

```
0x07  ->  0000 0111  ->  00000111
```

Setiap simbol harus tepat 4 bit, jadi nol di depan tetap ditulis.

## Hex dan desimal

**Hex ke desimal:** kalikan angka kiri dengan 16, lalu tambah angka kanan.

```
0x4C  ->  4 x 16 + 12 = 76
```

**Desimal ke hex:** bagi dengan 16. Hasil bagi di kiri, sisa di kanan.

```
20  ->  20 : 16 = 1 sisa 4  ->  0x14
16  ->  16 : 16 = 1 sisa 0  ->  0x10
```

Nol di belakang mengubah nilai: `0x1` = 1, sedangkan `0x10` = 16. Nol di depan tidak: `0x1` = `0x01`.

## Menjumlahkan hex

Mulai dari kanan. Kalau hasilnya 16 atau lebih, kurangi 16 dan simpan 1 ke kiri.

```
0x25 + 0x1B

Kanan : 5 + 11 = 16  ->  tulis 0, simpan 1
Kiri  : 2 + 1 + 1    ->  tulis 4

Hasil : 0x40
```

Kalau ada desimal, ubah ke hex dulu.

Urutannya: `0x68`, `0x69`, `0x6A` ... `0x6F`, `0x70`. Angka kiri baru naik setelah F.

## Dipakai untuk apa?

Biasanya untuk menulis **address** memori dan isi memori, karena lebih pendek daripada biner.

## Yang perlu diingat

- 1 simbol hex = 4 bit.
- 2 simbol hex = 1 byte.
- Hex hanya cara menulis. Di memori, isinya tetap bit.

---

[Sebelumnya](03-bilangan-minus.md) | [Daftar isi](daftar-isi.md) | [Berikutnya](05-ram-dan-memory-location.md)
