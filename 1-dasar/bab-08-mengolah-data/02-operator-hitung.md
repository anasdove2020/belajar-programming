# 8.2 Operator Hitung

> **Ibaratnya:** Seperti tombol di kalkulator.

| Operator&emsp;&emsp; | Artinya&emsp;&emsp; | Contoh&emsp;&emsp; | Hasil |
|:---|:---|:---|:---|
| `+` | tambah | `7 + 2` | 9 |
| `-` | kurang | `7 - 2` | 5 |
| `*` | kali | `7 * 2` | 14 |
| `/` | bagi | `7 / 2` | 3 |
| `%` | sisa bagi | `7 % 2` | 1 |

## Kenapa 5 / 2 hasilnya 2?

Karena keduanya `int`, hasilnya juga `int`. `int` tidak punya tempat untuk koma, jadi bagian komanya **dibuang**, bukan dibulatkan.

```csharp
Console.WriteLine(5 / 2);        // 2
Console.WriteLine(5 % 2);        // 1
Console.WriteLine(5 / 2.0 == 2.5);   // True
```

Kalau salah satunya `double`, hasilnya `double`.

## Gunanya %

- Memeriksa genap: `n % 2 == 0`
- Mengubah desimal ke hex: 20 / 16 = 1 dan 20 % 16 = 4, jadi `0x14`

## Urutan hitung

Kali, bagi, dan sisa bagi lebih dulu, baru tambah dan kurang. Pakai `( )` kalau ingin mengubahnya.

```csharp
Console.WriteLine(2 + 3 * 4);      // 14
Console.WriteLine((2 + 3) * 4);    // 20
```

## Bentuk singkat

| Singkat&emsp;&emsp; | Sama dengan |
|:---|:---|
| `x += 2;` | `x = x + 2;` |
| `x++;` | `x = x + 1;` |
| `x--;` | `x = x - 1;` |

## Yang perlu diingat

- `int` dibagi `int` hasilnya `int`.
- `%` memberi sisa bagi.

## Definisi (untuk interview)

- **Operator** adalah simbol yang melakukan operasi pada satu atau lebih value (*operand*).
  - *English:* An **operator** is a symbol that performs an operation on one or more values (operands).
- **Modulo** (`%`) adalah operator yang menghasilkan sisa pembagian.
  - *English:* **Modulo** (`%`) is an operator that returns the remainder of a division.

---

[Sebelumnya](01-if.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](03-konversi-tipe.md)
