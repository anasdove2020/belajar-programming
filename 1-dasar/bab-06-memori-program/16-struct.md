# 6.16 Struct

> **Ibaratnya:** Seperti membawa barangnya langsung di tangan, bukan membawa alamat gudangnya.

`struct` mirip class, tetapi **value type**. Isinya langsung ada di variable, tanpa address.

```csharp
Titik a = new Titik { x = 1, y = 2 };     // Langkah 1
Titik b = a;                              // Langkah 2
b.x = 4;                                  // Langkah 3
Console.WriteLine(a.x);                   // tetap 1

struct Titik
{
    public int x;
    public int y;
}
```

🔒 = isinya 0, tetapi address itu sudah di-allocate karena tipe datanya. `????????` = garbage value.

### Langkah 0: belum ada variable

| Area&emsp;&emsp; | Address&emsp;&emsp; | Value&emsp;&emsp;&emsp;&emsp; | Status&emsp;&emsp; | Milik&emsp;&emsp; | Byte ke-&emsp;&emsp; |
|:---|:---|:---|:---|:---|:---|
| 📘 stack | `0x100` | `????????` | 🟩 free |  |  |
| 📘 stack | `0x101` | `????????` | 🟩 free |  |  |
| 📘 stack | `0x102` | `????????` | 🟩 free |  |  |
| 📘 stack | `0x103` | `????????` | 🟩 free |  |  |
| 📘 stack | `0x104` | `????????` | 🟩 free |  |  |
| 📘 stack | `0x105` | `????????` | 🟩 free |  |  |
| 📘 stack | `0x106` | `????????` | 🟩 free |  |  |
| 📘 stack | `0x107` | `????????` | 🟩 free |  |  |
| 📘 stack | `0x108` | `????????` | 🟩 free |  |  |
| 📘 stack | `0x109` | `????????` | 🟩 free |  |  |
| 📘 stack | `0x10A` | `????????` | 🟩 free |  |  |
| 📘 stack | `0x10B` | `????????` | 🟩 free |  |  |
| 📘 stack | `0x10C` | `????????` | 🟩 free |  |  |
| 📘 stack | `0x10D` | `????????` | 🟩 free |  |  |
| 📘 stack | `0x10E` | `????????` | 🟩 free |  |  |
| 📘 stack | `0x10F` | `????????` | 🟩 free |  |  |

### Langkah 1: `a` dibuat

| Area&emsp;&emsp; | Address&emsp;&emsp; | Value&emsp;&emsp;&emsp;&emsp; | Status&emsp;&emsp; | Milik&emsp;&emsp; | Byte ke-&emsp;&emsp; |
|:---|:---|:---|:---|:---|:---|
| 📘 stack | `0x100` | `00000001` | 🟦 dipakai | **a.x = 1** | 1 dari 4 (int) |
| 📘 stack | `0x101` | `00000000` | 🟦 dipakai | a.x | 2 dari 4 (int) 🔒 |
| 📘 stack | `0x102` | `00000000` | 🟦 dipakai | a.x | 3 dari 4 (int) 🔒 |
| 📘 stack | `0x103` | `00000000` | 🟦 dipakai | a.x | 4 dari 4 (int) 🔒 |
| 📘 stack | `0x104` | `00000010` | 🟦 dipakai | **a.y = 2** | 1 dari 4 (int) |
| 📘 stack | `0x105` | `00000000` | 🟦 dipakai | a.y | 2 dari 4 (int) 🔒 |
| 📘 stack | `0x106` | `00000000` | 🟦 dipakai | a.y | 3 dari 4 (int) 🔒 |
| 📘 stack | `0x107` | `00000000` | 🟦 dipakai | a.y | 4 dari 4 (int) 🔒 |
| 📘 stack | `0x108` | `????????` | 🟩 free |  |  |
| 📘 stack | `0x109` | `????????` | 🟩 free |  |  |
| 📘 stack | `0x10A` | `????????` | 🟩 free |  |  |
| 📘 stack | `0x10B` | `????????` | 🟩 free |  |  |
| 📘 stack | `0x10C` | `????????` | 🟩 free |  |  |
| 📘 stack | `0x10D` | `????????` | 🟩 free |  |  |
| 📘 stack | `0x10E` | `????????` | 🟩 free |  |  |
| 📘 stack | `0x10F` | `????????` | 🟩 free |  |  |

### Langkah 2: `Titik b = a;`

Semua isinya disalin. Heap tidak dipakai.

| Area&emsp;&emsp; | Address&emsp;&emsp; | Value&emsp;&emsp;&emsp;&emsp; | Status&emsp;&emsp; | Milik&emsp;&emsp; | Byte ke-&emsp;&emsp; |
|:---|:---|:---|:---|:---|:---|
| 📘 stack | `0x100` | `00000001` | 🟦 dipakai | **a.x = 1** | 1 dari 4 (int) |
| 📘 stack | `0x101` | `00000000` | 🟦 dipakai | a.x | 2 dari 4 (int) 🔒 |
| 📘 stack | `0x102` | `00000000` | 🟦 dipakai | a.x | 3 dari 4 (int) 🔒 |
| 📘 stack | `0x103` | `00000000` | 🟦 dipakai | a.x | 4 dari 4 (int) 🔒 |
| 📘 stack | `0x104` | `00000010` | 🟦 dipakai | **a.y = 2** | 1 dari 4 (int) |
| 📘 stack | `0x105` | `00000000` | 🟦 dipakai | a.y | 2 dari 4 (int) 🔒 |
| 📘 stack | `0x106` | `00000000` | 🟦 dipakai | a.y | 3 dari 4 (int) 🔒 |
| 📘 stack | `0x107` | `00000000` | 🟦 dipakai | a.y | 4 dari 4 (int) 🔒 |
| 📘 stack | `0x108` | `00000001` | 🟨 dipakai | **b.x = 1** | 1 dari 4 (int) |
| 📘 stack | `0x109` | `00000000` | 🟨 dipakai | b.x | 2 dari 4 (int) 🔒 |
| 📘 stack | `0x10A` | `00000000` | 🟨 dipakai | b.x | 3 dari 4 (int) 🔒 |
| 📘 stack | `0x10B` | `00000000` | 🟨 dipakai | b.x | 4 dari 4 (int) 🔒 |
| 📘 stack | `0x10C` | `00000010` | 🟨 dipakai | **b.y = 2** | 1 dari 4 (int) |
| 📘 stack | `0x10D` | `00000000` | 🟨 dipakai | b.y | 2 dari 4 (int) 🔒 |
| 📘 stack | `0x10E` | `00000000` | 🟨 dipakai | b.y | 3 dari 4 (int) 🔒 |
| 📘 stack | `0x10F` | `00000000` | 🟨 dipakai | b.y | 4 dari 4 (int) 🔒 |

### Langkah 3: `b.x = 4;`

| Area&emsp;&emsp; | Address&emsp;&emsp; | Value&emsp;&emsp;&emsp;&emsp; | Status&emsp;&emsp; | Milik&emsp;&emsp; | Byte ke-&emsp;&emsp; |
|:---|:---|:---|:---|:---|:---|
| 📘 stack | `0x100` | `00000001` | 🟦 dipakai | **a.x = 1** | 1 dari 4 (int) |
| 📘 stack | `0x101` | `00000000` | 🟦 dipakai | a.x | 2 dari 4 (int) 🔒 |
| 📘 stack | `0x102` | `00000000` | 🟦 dipakai | a.x | 3 dari 4 (int) 🔒 |
| 📘 stack | `0x103` | `00000000` | 🟦 dipakai | a.x | 4 dari 4 (int) 🔒 |
| 📘 stack | `0x104` | `00000010` | 🟦 dipakai | **a.y = 2** | 1 dari 4 (int) |
| 📘 stack | `0x105` | `00000000` | 🟦 dipakai | a.y | 2 dari 4 (int) 🔒 |
| 📘 stack | `0x106` | `00000000` | 🟦 dipakai | a.y | 3 dari 4 (int) 🔒 |
| 📘 stack | `0x107` | `00000000` | 🟦 dipakai | a.y | 4 dari 4 (int) 🔒 |
| 📘 stack | `0x108` | `00000100` | 🟥 berubah | **b.x = 4** | 1 dari 4 (int) |
| 📘 stack | `0x109` | `00000000` | 🟥 berubah | b.x | 2 dari 4 (int) 🔒 |
| 📘 stack | `0x10A` | `00000000` | 🟥 berubah | b.x | 3 dari 4 (int) 🔒 |
| 📘 stack | `0x10B` | `00000000` | 🟥 berubah | b.x | 4 dari 4 (int) 🔒 |
| 📘 stack | `0x10C` | `00000010` | 🟨 dipakai | **b.y = 2** | 1 dari 4 (int) |
| 📘 stack | `0x10D` | `00000000` | 🟨 dipakai | b.y | 2 dari 4 (int) 🔒 |
| 📘 stack | `0x10E` | `00000000` | 🟨 dipakai | b.y | 3 dari 4 (int) 🔒 |
| 📘 stack | `0x10F` | `00000000` | 🟨 dipakai | b.y | 4 dari 4 (int) 🔒 |

`a` tidak ikut berubah.

## Class atau struct?

|&emsp;&emsp; | Class&emsp;&emsp; | Struct |
|:---|:---|:---|
| Jenis | reference type | value type |
| `b = a` | menyalin address | menyalin semua isi |
| Cocok untuk | hampir semua hal | data kecil, seperti titik atau warna |

Kalau ragu, pakai **class**.

## Yang perlu diingat

- `struct` = kumpulan data yang disalin utuh.
- `int`, `double`, `bool`, dan `decimal` sebenarnya juga struct.

## Definisi (untuk interview)

- **struct** adalah value type yang mengelompokkan beberapa data menjadi satu tipe. Berbeda dari class, assignment-nya menyalin seluruh isi, dan struct tidak mendukung inheritance dari class atau struct lain.
  - *English:* A **struct** is a value type that groups several pieces of data into one type. Unlike a class, assignment copies its entire contents, and it cannot inherit from a class or another struct.

---

[Sebelumnya](15-stack-overflow.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](17-area-memori-program.md)
