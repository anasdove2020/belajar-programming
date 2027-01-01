# 2.4 Heksadesimal

Biner itu panjang dan melelahkan dibaca. `0100110001000001` mudah salah lihat, bukan?

**Heksadesimal** (disingkat hex) adalah cara menulisnya dengan **lebih pendek**. Seperti menyingkat nama panjang.

## Hex punya 16 simbol

Angka biasa hanya 0 sampai 9. Kurang 6 simbol, jadi dipinjam huruf A sampai F.

| Hex&emsp;&emsp; | Nilai&emsp;&emsp; | Biner |
|:---|:---|:---|
| 0 | 0 | 0000 |
| 1 | 1 | 0001 |
| 2 | 2 | 0010 |
| 3 | 3 | 0011 |
| 4 | 4 | 0100 |
| 5 | 5 | 0101 |
| 6 | 6 | 0110 |
| 7 | 7 | 0111 |
| 8 | 8 | 1000 |
| 9 | 9 | 1001 |
| **A** | 10 | 1010 |
| **B** | 11 | 1011 |
| **C** | 12 | 1100 |
| **D** | 13 | 1101 |
| **E** | 14 | 1110 |
| **F** | 15 | 1111 |

**1 simbol hex = 4 bit.** Jadi 1 byte selalu cukup ditulis dengan 2 simbol.

## Biner ke hex

Potong per 4 bit, lalu lihat tabelnya:

```
01001100  -->  0100 1100  -->  4 C  -->  0x4C
```

Tanda `0x` di depan hanya memberi tahu: "ini hex".

## Hex ke biner

Kebalikannya:

```
0x07  -->  0000 0111  -->  00000111
```

## Hex ke angka biasa

Angka kiri dikali 16, lalu ditambah angka kanan.

```
0x4C  -->  4 x 16 = 64,  lalu 64 + 12 = 76
```

## Angka biasa ke hex

Ada berapa kelompok 16, dan sisanya berapa?

```
20  -->  ada 1 kelompok 16, sisa 4  -->  0x14
16  -->  ada 1 kelompok 16, sisa 0  -->  0x10
```

Hati-hati: `0x1` = 1, tetapi `0x10` = 16.

## Mengurutkan hex

Setelah 9 bukan 10, tetapi A. Setelah F, angka kirinya naik:

```
0x68  0x69  0x6A  0x6B  0x6C  0x6D  0x6E  0x6F  0x70
```

## Menjumlahkan hex

Mulai dari kanan. Kalau sampai 16 atau lebih, kurangi 16 dan simpan 1 ke kiri.

```
0x25 + 0x1B

Kanan : 5 + 11 = 16  -->  tulis 0, simpan 1
Kiri  : 2 + 1 + 1    -->  tulis 4

Hasil : 0x40
```

Kalau salah satunya angka biasa, ubah ke hex dulu.

## Yang perlu diingat

- Hex hanya cara menulis. Di memori, isinya tetap bit.
- 1 simbol = 4 bit, 2 simbol = 1 byte.
- Paling sering dipakai untuk menulis address memori.

## Definisi (untuk interview)

- **Heksadesimal** (*hexadecimal*) adalah sistem bilangan berbasis 16 yang memakai simbol 0–9 dan A–F. Satu digitnya mewakili tepat 4 bit, sehingga dipakai sebagai cara ringkas menulis biner.
  - *English:* **Hexadecimal** is a base-16 number system that uses the symbols 0–9 and A–F. Each digit represents exactly 4 bits, so it is used as a compact way to write binary.

---

[Sebelumnya](03-bilangan-minus.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](05-satuan-ukuran.md)
