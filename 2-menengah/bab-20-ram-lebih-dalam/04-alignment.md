# 20.4 Alignment

> **Ibaratnya:** Telur dikemas per 6. Mengambil satu kemasan mudah. Kalau 6 telurmu setengah di kemasan satu dan setengah di kemasan lain, kamu harus membuka dua kemasan.

CPU mengambil data per blok, bukan per byte. Jadi data paling mudah diambil kalau letaknya **pas**.

**Aturannya:** address data bisa dibagi habis oleh ukurannya.

| Tipe&emsp;&emsp; | Ukuran&emsp;&emsp; | Address yang pas |
|:---|:---|:---|
| `byte` | 1 | mana saja |
| `short` | 2 | `0x100`, `0x102`, `0x104` |
| `int` | 4 | `0x100`, `0x104`, `0x108` |
| `long` | 8 | `0x100`, `0x108`, `0x110` |

## Inilah asal-usul padding

```csharp
using System.Runtime.CompilerServices;

Console.WriteLine(Unsafe.SizeOf<A>());     // 12
Console.WriteLine(Unsafe.SizeOf<B>());     // 8

struct A { public byte x; public int y; public byte z; }
struct B { public int y; public byte x; public byte z; }
```

Isinya sama: satu `int` dan dua `byte`. Tetapi `A` menjadi 12 byte karena ada celah supaya `int`-nya pas.

Pada `struct`, urutan field mengikuti tulisanmu. Pada `class`, .NET boleh menyusun ulang supaya hemat.

## Kalau tidak pas?

Di x64 umumnya tetap jalan, tetapi bisa lebih lambat. Di beberapa CPU lain bisa error.

## Yang perlu diingat

- Alignment = meletakkan data di address yang pas.
- Padding = celah yang muncul karenanya.

## Definisi (untuk interview)

- **Data alignment** adalah penempatan data di address yang merupakan kelipatan dari ukuran tertentu, biasanya ukuran datanya, supaya akses CPU efisien.
  - *English:* **Data alignment** is placing data at addresses that are multiples of a certain size, usually the size of the data, so the CPU can access it efficiently.

---

[Sebelumnya](03-kecepatan-ram.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](05-virtual-memory.md)
