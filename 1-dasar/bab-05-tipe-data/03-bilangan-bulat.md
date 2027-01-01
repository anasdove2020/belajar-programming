# 5.3 Bilangan Bulat

> **Ibaratnya:** Seperti memilih ukuran kotak. Kotak kecil hemat tempat, kotak besar muat lebih banyak.

C# punya 8 tipe utama: 4 ukuran, masing-masing dengan versi bisa minus dan tidak bisa minus.

| Tipe&emsp;&emsp; | Byte&emsp;&emsp; | Bit&emsp;&emsp; | Minus?&emsp;&emsp; | Terkecil&emsp;&emsp; | Terbesar |
|:---|:---|:---|:---|:---|:---|
| sbyte | 1 | 8 | bisa | -128 | 127 |
| byte | 1 | 8 | tidak | 0 | 255 |
| short | 2 | 16 | bisa | -32.768 | 32.767 |
| ushort | 2 | 16 | tidak | 0 | 65.535 |
| int | 4 | 32 | bisa | -2.147.483.648 | 2.147.483.647 |
| uint | 4 | 32 | tidak | 0 | 4.294.967.295 |
| long | 8 | 64 | bisa | -9.223.372.036.854.775.808 | 9.223.372.036.854.775.807 |
| ulong | 8 | 64 | tidak | 0 | 18.446.744.073.709.551.615 |

- `u` = *unsigned*, tidak bisa minus.
- `s` pada `sbyte` = *signed*, bisa minus.

## Menulisnya dalam byte

Cari binernya, lalu tambah 0 di **kiri** sampai ukurannya pas:

| Tipe&emsp;&emsp; | 55 dalam biner |
|:---|:---|
| byte | `00110111` |
| short | `00000000 00110111` |
| int | `00000000 00000000 00000000 00110111` |

## Overflow

Apa yang terjadi kalau angkanya melewati batas?

```csharp
byte angka = 255;
angka++;            // tambah 1
```

```
  11111111   (255)
+        1
----------
1 00000000   butuh 9 bit, padahal tempatnya hanya 8
```

Bit kesembilan hilang, jadi hasilnya **0**. Ini disebut **overflow**.

## Pilih yang mana?

- Biasanya: **`int`**
- Bisa lebih dari sekitar 2 miliar: **`long`**

## Yang perlu diingat

- Makin banyak byte, makin besar jangkauannya.
- Untuk angka plus, nol tambahan ditaruh di kiri.
- Melewati batas menyebabkan overflow.

## Definisi (untuk interview)

- **Integer** adalah tipe data untuk bilangan bulat, tanpa bagian pecahan.
  - *English:* An **integer** is a data type for whole numbers, without a fractional part.
- **Integer overflow** adalah keadaan ketika hasil perhitungan melewati batas yang bisa ditampung tipe datanya.
  - *English:* **Integer overflow** occurs when the result of a calculation exceeds the range its data type can hold.

---

[Sebelumnya](02-tipe-data.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](04-little-endian.md)
