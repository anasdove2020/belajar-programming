# 14.2 Enum dan Record

## Enum: daftar pilihan yang tetap

```csharp
Status s = Status.Dikirim;
Console.WriteLine(s);            // Dikirim
Console.WriteLine((int)s);       // 1

enum Status { Baru, Dikirim, Selesai }
```

Di memori, enum hanyalah **angka** (biasanya `int`, 4 byte), mulai dari 0.

**Kenapa tidak memakai angka atau string saja?** `if (s == 1)` sulit dimengerti, dan `"dikrim"` yang salah ketik tidak ketahuan. Salah ketik nama enum ditolak compiler.

## Record: object yang isinya data

```csharp
var a = new Titik(1, 2);
var b = new Titik(1, 2);
var c = a with { Y = 4 };

Console.WriteLine(a == b);       // True
Console.WriteLine(c);            // Titik { X = 1, Y = 4 }

record Titik(int X, int Y);
```

|&emsp;&emsp; | class&emsp;&emsp; | record |
|:---|:---|:---|
| `a == b` membandingkan | address | isinya |
| Dicetak | nama class | nama dan isinya |
| Disalin dengan `with` | tidak bisa | bisa |

`record` tetap **reference type**. Hanya cara membandingkannya yang berbeda.

## Yang perlu diingat

- Pilihan tetap: `enum`. Pembawa data: `record`.
- `with` membuat object **baru**, dan yang lama tidak berubah.

## Definisi (untuk interview)

- **enum** adalah value type yang berisi sekumpulan konstanta bernama.
  - *English:* An **enum** is a value type that defines a set of named constants.
- **record** adalah tipe C# untuk membawa data, dengan perbandingan berdasarkan isi (*value equality*) yang dibuatkan compiler.
  - *English:* A **record** is a C# type for carrying data, with compiler-generated value equality.

---

[Sebelumnya](01-generic.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](03-delegate-dan-lambda.md)
