# 5.4 Little-Endian

> **Ibaratnya:** Seperti memasukkan kereta ke garasi mulai dari gerbong paling belakang. Gerbongnya tetap sama, hanya urutan masuknya yang terbalik.

Satu memory location hanya muat 1 byte. Kalau datanya lebih dari 1 byte, urutannya bagaimana?

## Byte paling kanan disimpan lebih dulu

Cara ini bernama **little-endian**, dan dipakai oleh hampir semua komputer sekarang.

Contoh: 256 sebagai `short` (2 byte).

```
Di kertas : 00000001 00000000
            byte kiri  byte kanan
```

| Address&emsp;&emsp; | Isi |
|:---|:---|
| 100 | `00000000` (byte kanan) |
| 101 | `00000001` (byte kiri) |

## Contoh int

5 sebagai `int`, mulai dari address 100:

```
Di kertas : 00000000 00000000 00000000 00000101
```

| Address&emsp;&emsp; | Isi |
|:---|:---|
| 100 | `00000101` |
| 101 | `00000000` |
| 102 | `00000000` |
| 103 | `00000000` |


## Yang dibalik hanya urutan byte

Bit **di dalam** setiap byte tidak dibalik. `00000101` tetap `00000101`.

## Letak tanda minus

Bit tanda ada di paling kiri saat ditulis di kertas. Jadi untuk `short`, `int`, `long`, `float`, dan `double`, bit itu berada di **memory location terakhir**. `decimal` punya susunan sendiri.

## Yang perlu diingat

- Little-endian: byte paling kanan masuk ke address terkecil.
- Hanya urutan byte yang dibalik, bukan bit-nya.

## Definisi (untuk interview)

- **Endianness** adalah urutan penyimpanan byte dari data yang terdiri dari beberapa byte.
  - *English:* **Endianness** is the order in which the bytes of a multi-byte value are stored.
- **Little-endian** menyimpan byte yang nilainya paling kecil (*least significant byte*) di address terendah. **Big-endian** sebaliknya.
  - *English:* **Little-endian** stores the least significant byte at the lowest address. **Big-endian** does the opposite.

---

[Sebelumnya](03-bilangan-bulat.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](05-pecahan-biner.md)
