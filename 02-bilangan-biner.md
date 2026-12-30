# 2. Bilangan Biner

Biner adalah cara menulis angka hanya dengan simbol **0 dan 1**.

## Nilai setiap posisi

Setiap posisi punya nilai. Dari kanan ke kiri, nilainya selalu dikali 2:

```
128   64   32   16   8   4   2   1
```

## Biner ke desimal

Jumlahkan nilai dari bit yang menyala. Contoh `00110111`:

```
Nilai bit | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1
----------|-----|----|----|----|---|---|---|---
Bit       | 0   | 0  | 1  | 1  | 0 | 1 | 1 | 1

32 + 16 + 4 + 2 + 1 = 55
```

## Desimal ke biner

Mulai dari nilai terbesar, lalu tanya: **"muat tidak?"**

- Muat: tulis 1, lalu kurangi angkanya.
- Tidak muat: tulis 0.

Contoh 55:

```
Nilai bit | Sisa | Muat? | Bit | Sisa baru
----------|------|-------|-----|----------
128       | 55   | tidak | 0   | 55
64        | 55   | tidak | 0   | 55
32        | 55   | ya    | 1   | 23
16        | 23   | ya    | 1   | 7
8         | 7    | tidak | 0   | 7
4         | 7    | ya    | 1   | 3
2         | 3    | ya    | 1   | 1
1         | 1    | ya    | 1   | 0
```

Baca kolom Bit dari atas ke bawah: `00110111`

## Angka terbesar

Kalau 8 bit menyala semua: 128 + 64 + 32 + 16 + 8 + 4 + 2 + 1 = **255**.

Jadi 1 byte bisa menyimpan 0 sampai 255. Totalnya 256 angka, karena 0 ikut dihitung.

## Yang perlu diingat

- Nilai posisi: 128, 64, 32, 16, 8, 4, 2, 1.
- Biner ke desimal: jumlahkan yang menyala.
- Desimal ke biner: tanya "muat tidak?" dari yang terbesar.

---

[Sebelumnya](01-bit-dan-byte.md) | [Daftar isi](daftar-isi.md) | [Berikutnya](03-bilangan-minus.md)
