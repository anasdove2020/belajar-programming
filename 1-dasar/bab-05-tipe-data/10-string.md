# 5.10 String

> **Ibaratnya:** Seperti manik-manik yang dirangkai. Satu manik adalah satu huruf, dan di depannya tertulis ada berapa manik.

`string` menyimpan **tulisan**, yaitu deretan `char` yang berjejer di memori.

```csharp
string kata = "HALO";
```

## Isinya di memori

Komputer perlu tahu di mana tulisannya berhenti, jadi **jumlah karakternya ikut disimpan**:

| Address&emsp;&emsp; | Isi&emsp;&emsp; | Artinya |
|:---|:---|:---|
| 100 - 103 | 4 | ada 4 karakter (int) |
| 104 - 105 | 72 | H |
| 106 - 107 | 65 | A |
| 108 - 109 | 76 | L |
| 110 - 111 | 79 | O |

Jumlahnya bisa diambil dengan `kata.Length`.

## Berapa byte?

Tergantung panjang tulisannya:

```
4 + (jumlah karakter x 2)
```

| Tulisan&emsp;&emsp; | Karakter&emsp;&emsp; | Hitungan&emsp;&emsp; | Total |
|:---|:---|:---|:---|
| `"HI"` | 2 | 4 + 4 | 8 byte |
| `"HALO"` | 4 | 4 + 8 | 12 byte |
| `"Saya 25"` | 7 | 4 + 14 | 18 byte |

Spasi juga dihitung sebagai karakter.

Ini hitungan sederhana. C# yang asli menambahkan sekitar 18 byte untuk keperluan internal setiap `string`.

## Kutip satu dan kutip dua

| Ditulis&emsp;&emsp; | Tipe&emsp;&emsp; | Yang disimpan |
|:---|:---|:---|
| `'A'` | char | 65 |
| `"A"` | string | panjangnya (1), lalu 65 |

Ini aturan C#. Di Python dan JavaScript, kedua kutip artinya sama. Tanda kutipnya sendiri tidak ikut disimpan.

## Yang perlu diingat

- `string` = deretan `char` + jumlahnya.
- Ukurannya tidak tetap.
- `string` memakai kutip dua, `char` memakai kutip satu.

## Definisi (untuk interview)

- **string** adalah tipe data untuk teks, yaitu urutan karakter. Di C#, string adalah reference type yang immutable dan berisi urutan `char` UTF-16.
  - *English:* A **string** is a data type for text, which is a sequence of characters. In C#, a string is an immutable reference type that contains a sequence of UTF-16 `char` values.

---

[Sebelumnya](09-char.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](11-bool.md)
