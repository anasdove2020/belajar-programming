# 5.6 Float dan Double

> **Ibaratnya:** Seperti menulis angka besar dengan singkat: "3 juta", bukan "3.000.000". Yang disimpan adalah angkanya dan seberapa jauh komanya digeser.

Nama `float` berasal dari *floating point*, artinya koma yang bisa berpindah.

## Tiga bagian

| Bagian&emsp;&emsp; | float&emsp;&emsp; | double |
|:---|:---|:---|
| Tanda | 1 bit | 1 bit |
| Geseran koma | 8 bit | 11 bit |
| Angkanya | 23 bit | 52 bit |
| Total | 32 bit | 64 bit |
| Geseran ditambah | 127 | 1023 |

Cara kerja keduanya sama, hanya ukurannya yang berbeda.

## Contoh lengkap: -9.625 menjadi float

**1. Tentukan tanda.** Minus, jadi `1`. (Plus = 0.)

**2. Ubah ke biner.** 9.625 = `1001.101`

**3. Rapikan.** Geser koma sampai tersisa satu angka 1 di depannya:

```
1001.101  ->  1.001101     digeser ke kiri 3 kali
```

**4. Tambah geseran dengan 127.** 3 + 127 = 130 = `10000010`

**5. Ambil yang di belakang koma setelah dirapikan**, lalu tambah 0 di **kanan** sampai 23 bit:

```
001101 00000000000000000
```

**6. Sambung, lalu pecah per 8 bit:**

```
1 | 10000010 | 00110100000000000000000

11000001 00011010 00000000 00000000
```

## Kenapa begitu?

- **Kenapa angka 1 di depan koma tidak disimpan?** Karena setelah dirapikan pasti selalu 1. CPU menambahkannya kembali saat membaca.
- **Kenapa ditambah 127?** Supaya geseran minus pun tersimpan sebagai angka plus.
- **Kenapa nolnya di kanan?** Karena ini angka di belakang koma. 0.5 sama dengan 0.500.

## Arah geseran

| Contoh&emsp;&emsp; | Dirapikan&emsp;&emsp; | Arah&emsp;&emsp; | Geseran |
|:---|:---|:---|:---|
| 101.1 | 1.011 | ke kiri 2 kali | 2 |
| 0.1001 | 1.001 | ke kanan 1 kali | -1 |

## Jangkauan dan ketelitian

| Tipe&emsp;&emsp; | Terbesar&emsp;&emsp; | Ketelitian |
|:---|:---|:---|
| float | 3,4 x 10^38 | sekitar 7 angka |
| double | 1,8 x 10^308 | sekitar 15 angka |

`float` bisa sangat besar walaupun hanya 4 byte, karena yang disimpan adalah angka depan dan geserannya, bukan semua digitnya. Akibatnya, sebagian angka terlewati. Contohnya, 16.777.217 tersimpan sebagai 16.777.216.

## Yang perlu diingat

- Bagiannya: tanda, geseran, angkanya.
- Ambil 23 bit dari biner yang **sudah dirapikan**.
- `double` adalah `float` dengan tempat lebih besar.

## Definisi (untuk interview)

- **Floating point** adalah cara menyimpan bilangan real sebagai tanda, eksponen, dan mantissa (*significand*), menurut standar IEEE 754.
  - *English:* **Floating point** is a way to represent real numbers using a sign, an exponent, and a mantissa (significand), as defined by the IEEE 754 standard.
- **float** adalah floating point 32 bit dengan ketelitian sekitar 6–9 digit. **double** adalah floating point 64 bit dengan ketelitian sekitar 15–17 digit.
  - *English:* **float** is a 32-bit floating-point type with about 6–9 digits of precision. **double** is a 64-bit floating-point type with about 15–17 digits of precision.

---

[Sebelumnya](05-pecahan-biner.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](07-decimal.md)
