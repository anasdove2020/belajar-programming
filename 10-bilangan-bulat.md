# 10. Bilangan Bulat

C# punya 8 tipe utama: 4 ukuran, masing-masing dengan versi bisa minus dan tidak bisa minus.

```
Tipe   | Byte | Bit | Minus? | Terkecil                   | Terbesar
-------|------|-----|--------|----------------------------|---------------------------
sbyte  | 1    | 8   | bisa   | -128                       | 127
byte   | 1    | 8   | tidak  | 0                          | 255
short  | 2    | 16  | bisa   | -32.768                    | 32.767
ushort | 2    | 16  | tidak  | 0                          | 65.535
int    | 4    | 32  | bisa   | -2.147.483.648             | 2.147.483.647
uint   | 4    | 32  | tidak  | 0                          | 4.294.967.295
long   | 8    | 64  | bisa   | -9.223.372.036.854.775.808 | 9.223.372.036.854.775.807
ulong  | 8    | 64  | tidak  | 0                          | 18.446.744.073.709.551.615
```

- `u` = *unsigned*, tidak bisa minus.
- `s` pada `sbyte` = *signed*, bisa minus.

## Menulisnya dalam byte

Cari binernya, lalu tambah 0 di **kiri** sampai ukurannya pas:

```
Tipe  | 55 dalam biner
------|------------------------------------
byte  | 00110111
short | 00000000 00110111
int   | 00000000 00000000 00000000 00110111
```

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

---

[Sebelumnya](09-tipe-data.md) | [Daftar isi](daftar-isi.md) | [Berikutnya](11-little-endian.md)
