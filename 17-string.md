# 17. String

`string` menyimpan **tulisan**, yaitu deretan `char` yang berjejer di memori.

```csharp
string kata = "HALO";
```

## Isinya di memori

Komputer perlu tahu di mana tulisannya berhenti, jadi **jumlah karakternya ikut disimpan**:

```
Address   | Isi | Artinya
----------|-----|---------------------
100 - 103 | 4   | ada 4 karakter (int)
104 - 105 | 72  | H
106 - 107 | 65  | A
108 - 109 | 76  | L
110 - 111 | 79  | O
```

Jumlahnya bisa diambil dengan `kata.Length`.

## Berapa byte?

Tergantung panjang tulisannya:

```
4 + (jumlah karakter x 2)
```

```
Tulisan   | Karakter | Hitungan  | Total
----------|----------|-----------|--------
"HI"      | 2        | 4 + 4     | 8 byte
"HALO"    | 4        | 4 + 8     | 12 byte
"Saya 25" | 7        | 4 + 14    | 18 byte
```

Spasi juga dihitung sebagai karakter.

Ini hitungan sederhana. C# yang asli menambahkan sekitar 18 byte untuk keperluan internal setiap `string`.

## Kutip satu dan kutip dua

```
Ditulis | Tipe   | Yang disimpan
--------|--------|-----------------------
'A'     | char   | 65
"A"     | string | panjangnya (1), lalu 65
```

Ini aturan C#. Di Python dan JavaScript, kedua kutip artinya sama. Tanda kutipnya sendiri tidak ikut disimpan.

## Yang perlu diingat

- `string` = deretan `char` + jumlahnya.
- Ukurannya tidak tetap.
- `string` memakai kutip dua, `char` memakai kutip satu.

---

[Sebelumnya](16-char.md) | [Daftar isi](daftar-isi.md) | [Berikutnya](18-bool.md)
