# 5.5 Pecahan dalam Biner

> **Ibaratnya:** Seperti memotong kue: setengah, lalu setengahnya lagi, lalu setengahnya lagi.

## Nilai di kanan koma

Setiap geser ke kanan, nilainya dibagi 2. Aturan ini diteruskan melewati koma:

```
8   4   2   1  koma  0.5   0.25   0.125   0.0625
```

Di desimal polanya sama, tetapi dibagi 10: 1, lalu 0.1, lalu 0.01.

## Biner ke desimal

```
100.011 = 4 + 0.25 + 0.125 = 4.375
```

## Desimal ke biner

Pisahkan bagian bulat dan bagian koma. Bagian bulat diubah seperti biasa. Bagian koma **dikali 2 terus**:

- Angka di depan koma hasilnya adalah bit-nya.
- Sisa di belakang koma dibawa ke baris berikutnya.
- Berhenti kalau sisanya 0.

Contoh 9.625:

```
9 = 1001

0.625 x 2 = 1.25   ->  bit 1, bawa 0.25
0.25  x 2 = 0.5    ->  bit 0, bawa 0.5
0.5   x 2 = 1      ->  bit 1, selesai

9.625 = 1001.101
```

Jangan lupa menulis komanya. `10.1` adalah 2.5, sedangkan `101` adalah 5.

## Ada yang tidak pernah selesai

Contohnya 0.1:

```
0.1 x 2 = 0.2   ->  0
0.2 x 2 = 0.4   ->  0
0.4 x 2 = 0.8   ->  0
0.8 x 2 = 1.6   ->  1, bawa 0.6
0.6 x 2 = 1.2   ->  1, bawa 0.2     <- kembali ke 0.2, berputar terus

0.1 = 0.000110011001100...
```

Ini seperti 1/3 = 0.3333... di desimal.

## Yang perlu diingat

- Nilai di kanan koma: 0.5, 0.25, 0.125, dan seterusnya.
- Bagian koma: kali 2 terus, ambil angka di depan koma.
- 0.1 tidak bisa ditulis tepat dalam biner.

## Definisi (untuk interview)

- **Pecahan biner** (*binary fraction*) adalah cara menulis pecahan dalam basis 2, dengan posisi di kanan koma bernilai 1/2, 1/4, 1/8, dan seterusnya. Pecahan seperti 0,1 tidak punya bentuk biner yang berhenti, sehingga hanya bisa disimpan sebagai pendekatan.
  - *English:* A **binary fraction** is a fraction written in base 2, where the positions after the point are worth 1/2, 1/4, 1/8, and so on. Fractions such as 0.1 have no finite binary form, so they can only be stored as approximations.

---

[Sebelumnya](04-little-endian.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](06-float-dan-double.md)
