# 9. Tipe Data

Isi memori selalu bit. **Tipe data** memberi tahu compiler tiga hal:

1. **Cara membaca** pola bit-nya
2. **Berapa byte** yang dipakai
3. **Apa yang boleh dilakukan** dengannya

## Pola sama, arti berbeda

```
Isi memori        | Tipe  | Dibaca sebagai
------------------|-------|---------------
00000000 01000001 | short | 65
00000000 01000001 | char  | A
```

## Empat jenis tipe data

```
Jenis            | Tipe di C#               | Contoh isi
-----------------|--------------------------|--------------
Bilangan bulat   | byte, short, int, long   | 20
Bilangan berkoma | float, double, decimal   | 99.95
Tulisan          | char, string             | 'A', "HALO"
Ya / tidak       | bool                     | true, false
```

## Ukuran tipe

```
Tipe    | Byte
--------|---------------------------
bool    | 1
byte    | 1
char    | 2
short   | 2
int     | 4
float   | 4
long    | 8
double  | 8
decimal | 16
string  | tergantung panjang tulisan
```

Selain `string`, ukurannya **selalu tetap**. `int` tetap 4 byte walaupun isinya cuma 5.

## Yang perlu diingat

- Tipe data = cara membaca + ukuran + apa yang boleh dilakukan.
- Tanpa tipe, pola bit tidak punya arti.

---

[Sebelumnya](08-variable.md) | [Daftar isi](daftar-isi.md) | [Berikutnya](10-bilangan-bulat.md)
