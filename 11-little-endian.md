# 11. Little-Endian

Satu memory location hanya muat 1 byte. Kalau datanya lebih dari 1 byte, urutannya bagaimana?

## Byte paling kanan disimpan lebih dulu

Cara ini bernama **little-endian**, dan dipakai oleh hampir semua komputer sekarang.

Contoh: 256 sebagai `short` (2 byte).

```
Di kertas : 00000001 00000000
            byte kiri  byte kanan
```

```
Address | Isi
--------|---------
100     | 00000000     <- byte kanan
101     | 00000001     <- byte kiri
```

## Contoh int

5 sebagai `int`, mulai dari address 100:

```
Di kertas : 00000000 00000000 00000000 00000101

Address | Isi
--------|---------
100     | 00000101
101     | 00000000
102     | 00000000
103     | 00000000
```

## Yang dibalik hanya urutan byte

Bit **di dalam** setiap byte tidak dibalik. `00000101` tetap `00000101`.

## Letak tanda minus

Bit tanda ada di paling kiri saat ditulis di kertas. Jadi untuk `short`, `int`, `long`, `float`, dan `double`, bit itu berada di **memory location terakhir**. `decimal` punya susunan sendiri.

## Yang perlu diingat

- Little-endian: byte paling kanan masuk ke address terkecil.
- Hanya urutan byte yang dibalik, bukan bit-nya.

---

[Sebelumnya](10-bilangan-bulat.md) | [Daftar isi](daftar-isi.md) | [Berikutnya](12-pecahan-biner.md)
