# 5.2 Tipe Data

> **Ibaratnya:** Seperti label di toples. Isinya sama-sama bubuk putih, tetapi labelnya memberi tahu itu gula atau garam.

Isi memori selalu bit. **Tipe data** memberi tahu compiler tiga hal:

1. **Cara membaca** pola bit-nya
2. **Berapa byte** yang dipakai
3. **Apa yang boleh dilakukan** dengannya

## Pola sama, arti berbeda

| Isi memori&emsp;&emsp; | Tipe&emsp;&emsp; | Dibaca sebagai |
|:---|:---|:---|
| `00000000 01000001` | short | 65 |
| `00000000 01000001` | char | A |

## Empat jenis tipe data

| Jenis&emsp;&emsp; | Tipe di C#&emsp;&emsp; | Contoh isi |
|:---|:---|:---|
| Bilangan bulat | byte, short, int, long | 20 |
| Bilangan berkoma | float, double, decimal | 99.95 |
| Tulisan | char, string | 'A', "HALO" |
| Ya / tidak | bool | true, false |

## Ukuran tipe

| Tipe&emsp;&emsp; | Byte |
|:---|:---|
| bool | 1 |
| byte | 1 |
| char | 2 |
| short | 2 |
| int | 4 |
| float | 4 |
| long | 8 |
| double | 8 |
| decimal | 16 |
| string | tergantung panjang tulisan |

Selain `string`, ukurannya **selalu tetap**. `int` tetap 4 byte walaupun isinya cuma 5.

## Yang perlu diingat

- Tipe data = cara membaca + ukuran + apa yang boleh dilakukan.
- Tanpa tipe, pola bit tidak punya arti.

## Definisi (untuk interview)

- **Tipe data** (*data type*) adalah penggolongan data yang menentukan value apa yang bisa disimpan, berapa ukurannya, dan operasi apa yang boleh dilakukan.
  - *English:* A **data type** is a classification of data that determines which values can be stored, how much space they take, and which operations are allowed.

---

[Sebelumnya](01-variable.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](03-bilangan-bulat.md)
