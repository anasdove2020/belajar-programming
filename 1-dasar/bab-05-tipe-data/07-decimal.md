# 5.7 Decimal

> **Ibaratnya:** Seperti mencatat Rp 99,95 sebagai "9995, komanya 2 angka dari kanan". Jadi tidak ada yang dibulatkan.

`decimal` tidak memakai biner berkoma. Ia menyimpan **bilangan bulat** dan **posisi komanya**.

| Nilai&emsp;&emsp; | Angka tanpa koma&emsp;&emsp; | Angka di belakang koma |
|:---|:---|:---|
| 5.5 | 55 | 1 |
| 0.55 | 55 | 2 |
| 99.95 | 9995 | 2 |

## Susunan 16 byte

| Byte&emsp;&emsp; | Jumlah&emsp;&emsp; | Isi |
|:---|:---|:---|
| 1 | 1 | tanda, di bit paling kiri |
| 2 | 1 | jumlah angka di belakang koma (0 - 28) |
| 3 - 4 | 2 | tidak dipakai, selalu 0 |
| 5 - 16 | 12 | angka setelah komanya dihilangkan |

Nomor byte ini adalah urutan di kertas supaya mudah dibaca. Urutan di memori berbeda.

## Contoh lengkap: -3.125

**1. Tentukan tanda.** Minus, jadi byte 1 = `10000000`.

**2. Buang komanya.** 3.125 menjadi 3125, dengan 3 angka di belakang koma. Byte 2 = `00000011`.

**3. Ubah 3125 ke biner, pecah per 8 bit dari kanan.** Hasilnya `00001100 00110101`.

**4. Tambah byte nol di kiri sampai 12 byte.**

```
Byte 1      : 10000000
Byte 2      : 00000011
Byte 3 - 4  : 00000000 00000000
Byte 5 - 16 : (10 byte nol) 00001100 00110101
```

## Kenapa terbesarnya hanya 7,9 x 10^28?

Geseran `decimal` hanya bisa **mengecilkan** angka. Jadi yang terbesar adalah bilangan bulat terbesar yang muat di 12 byte. `float` dan `double` bisa mengecilkan dan membesarkan.

## Menulisnya di C#

```csharp
decimal harga = 99.95m;
```

Huruf `m` memberi tahu compiler bahwa ini `decimal`. Di kode, koma ditulis dengan titik.

## Yang perlu diingat

- `decimal` = bilangan bulat + posisi koma.
- 0.1 tersimpan **tepat**.
- Bit tanda ada di paling kiri: `10000000`, bukan `00000001`.

## Definisi (untuk interview)

- **decimal** adalah tipe data C# berukuran 128 bit yang menyimpan angka dalam basis 10, dengan ketelitian 28–29 digit. Cocok untuk uang, karena pecahan desimal seperti 0,1 tersimpan tepat.
  - *English:* **decimal** is a 128-bit C# data type that stores numbers in base 10 with 28–29 digits of precision. It is suitable for money because decimal fractions such as 0.1 are stored exactly.

---

[Sebelumnya](06-float-dan-double.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](08-memilih-tipe-berkoma.md)
