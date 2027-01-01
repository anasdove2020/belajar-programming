# 6.14 Method dan Memori

> **Ibaratnya:** Mengirim value seperti memberi fotokopi. Mengirim address seperti memberi kunci.

Saat sebuah variable dikirim ke method, **isinya disalin**. Sama seperti tanda `=`.

- Value type: yang disalin value-nya.
- Reference type: yang disalin address-nya.

## Mengirim value type

```csharp
int a = 1;
Ubah(a);
Console.WriteLine(a);     // tetap 1

void Ubah(int n)
{
    n = 4;
}
```

`n` adalah salinan. Mengubah `n` tidak menyentuh `a`.

## Mengirim reference type

```csharp
int[] x = { 1 };          // Langkah 1
Ubah(x);                  // Langkah 2 sampai 4
Console.WriteLine(x[0]);  // 4

void Ubah(int[] p)
{
    p[0] = 4;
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
| ... | | | | | |
| 📦 heap | `0x500` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x501` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x502` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x503` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x504` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x505` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x506` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x507` | `????????` | 🟩 free |  |  |

### Langkah 1: `int[] x = { 1 };`

| Area&emsp;&emsp; | Address&emsp;&emsp; | Value&emsp;&emsp;&emsp;&emsp; | Status&emsp;&emsp; | Milik&emsp;&emsp; | Byte ke-&emsp;&emsp; |
|:---|:---|:---|:---|:---|:---|
| 📘 stack | `0x100` | `00000000` | 🟦 dipakai | **x = address 0x500** | 1 dari 8 (address) |
| 📘 stack | `0x101` | `00000101` | 🟦 dipakai | x | 2 dari 8 (address) |
| 📘 stack | `0x102` | `00000000` | 🟦 dipakai | x | 3 dari 8 (address) 🔒 |
| 📘 stack | `0x103` | `00000000` | 🟦 dipakai | x | 4 dari 8 (address) 🔒 |
| 📘 stack | `0x104` | `00000000` | 🟦 dipakai | x | 5 dari 8 (address) 🔒 |
| 📘 stack | `0x105` | `00000000` | 🟦 dipakai | x | 6 dari 8 (address) 🔒 |
| 📘 stack | `0x106` | `00000000` | 🟦 dipakai | x | 7 dari 8 (address) 🔒 |
| 📘 stack | `0x107` | `00000000` | 🟦 dipakai | x | 8 dari 8 (address) 🔒 |
| 📘 stack | `0x108` | `????????` | 🟩 free |  |  |
| 📘 stack | `0x109` | `????????` | 🟩 free |  |  |
| 📘 stack | `0x10A` | `????????` | 🟩 free |  |  |
| 📘 stack | `0x10B` | `????????` | 🟩 free |  |  |
| 📘 stack | `0x10C` | `????????` | 🟩 free |  |  |
| 📘 stack | `0x10D` | `????????` | 🟩 free |  |  |
| 📘 stack | `0x10E` | `????????` | 🟩 free |  |  |
| 📘 stack | `0x10F` | `????????` | 🟩 free |  |  |
| ... | | | | | |
| 📦 heap | `0x500` | `00000001` | 🟪 dipakai | **Length = 1** | 1 dari 4 (int) |
| 📦 heap | `0x501` | `00000000` | 🟪 dipakai | Length | 2 dari 4 (int) 🔒 |
| 📦 heap | `0x502` | `00000000` | 🟪 dipakai | Length | 3 dari 4 (int) 🔒 |
| 📦 heap | `0x503` | `00000000` | 🟪 dipakai | Length | 4 dari 4 (int) 🔒 |
| 📦 heap | `0x504` | `00000001` | 🟧 dipakai | **[0] = 1** | 1 dari 4 (int) |
| 📦 heap | `0x505` | `00000000` | 🟧 dipakai | [0] | 2 dari 4 (int) 🔒 |
| 📦 heap | `0x506` | `00000000` | 🟧 dipakai | [0] | 3 dari 4 (int) 🔒 |
| 📦 heap | `0x507` | `00000000` | 🟧 dipakai | [0] | 4 dari 4 (int) 🔒 |

### Langkah 2: `Ubah` dipanggil

`p` dibuat di stack, isinya salinan address dari `x`.

| Area&emsp;&emsp; | Address&emsp;&emsp; | Value&emsp;&emsp;&emsp;&emsp; | Status&emsp;&emsp; | Milik&emsp;&emsp; | Byte ke-&emsp;&emsp; |
|:---|:---|:---|:---|:---|:---|
| 📘 stack | `0x100` | `00000000` | 🟦 dipakai | **x = address 0x500** | 1 dari 8 (address) |
| 📘 stack | `0x101` | `00000101` | 🟦 dipakai | x | 2 dari 8 (address) |
| 📘 stack | `0x102` | `00000000` | 🟦 dipakai | x | 3 dari 8 (address) 🔒 |
| 📘 stack | `0x103` | `00000000` | 🟦 dipakai | x | 4 dari 8 (address) 🔒 |
| 📘 stack | `0x104` | `00000000` | 🟦 dipakai | x | 5 dari 8 (address) 🔒 |
| 📘 stack | `0x105` | `00000000` | 🟦 dipakai | x | 6 dari 8 (address) 🔒 |
| 📘 stack | `0x106` | `00000000` | 🟦 dipakai | x | 7 dari 8 (address) 🔒 |
| 📘 stack | `0x107` | `00000000` | 🟦 dipakai | x | 8 dari 8 (address) 🔒 |
| 📘 stack | `0x108` | `00000000` | 🟨 dipakai | **p = address 0x500** | 1 dari 8 (address) |
| 📘 stack | `0x109` | `00000101` | 🟨 dipakai | p | 2 dari 8 (address) |
| 📘 stack | `0x10A` | `00000000` | 🟨 dipakai | p | 3 dari 8 (address) 🔒 |
| 📘 stack | `0x10B` | `00000000` | 🟨 dipakai | p | 4 dari 8 (address) 🔒 |
| 📘 stack | `0x10C` | `00000000` | 🟨 dipakai | p | 5 dari 8 (address) 🔒 |
| 📘 stack | `0x10D` | `00000000` | 🟨 dipakai | p | 6 dari 8 (address) 🔒 |
| 📘 stack | `0x10E` | `00000000` | 🟨 dipakai | p | 7 dari 8 (address) 🔒 |
| 📘 stack | `0x10F` | `00000000` | 🟨 dipakai | p | 8 dari 8 (address) 🔒 |
| ... | | | | | |
| 📦 heap | `0x500` | `00000001` | 🟪 dipakai | **Length = 1** | 1 dari 4 (int) |
| 📦 heap | `0x501` | `00000000` | 🟪 dipakai | Length | 2 dari 4 (int) 🔒 |
| 📦 heap | `0x502` | `00000000` | 🟪 dipakai | Length | 3 dari 4 (int) 🔒 |
| 📦 heap | `0x503` | `00000000` | 🟪 dipakai | Length | 4 dari 4 (int) 🔒 |
| 📦 heap | `0x504` | `00000001` | 🟧 dipakai | **[0] = 1** | 1 dari 4 (int) |
| 📦 heap | `0x505` | `00000000` | 🟧 dipakai | [0] | 2 dari 4 (int) 🔒 |
| 📦 heap | `0x506` | `00000000` | 🟧 dipakai | [0] | 3 dari 4 (int) 🔒 |
| 📦 heap | `0x507` | `00000000` | 🟧 dipakai | [0] | 4 dari 4 (int) 🔒 |

### Langkah 3: `p[0] = 4;`

| Area&emsp;&emsp; | Address&emsp;&emsp; | Value&emsp;&emsp;&emsp;&emsp; | Status&emsp;&emsp; | Milik&emsp;&emsp; | Byte ke-&emsp;&emsp; |
|:---|:---|:---|:---|:---|:---|
| 📘 stack | `0x100` | `00000000` | 🟦 dipakai | **x = address 0x500** | 1 dari 8 (address) |
| 📘 stack | `0x101` | `00000101` | 🟦 dipakai | x | 2 dari 8 (address) |
| 📘 stack | `0x102` | `00000000` | 🟦 dipakai | x | 3 dari 8 (address) 🔒 |
| 📘 stack | `0x103` | `00000000` | 🟦 dipakai | x | 4 dari 8 (address) 🔒 |
| 📘 stack | `0x104` | `00000000` | 🟦 dipakai | x | 5 dari 8 (address) 🔒 |
| 📘 stack | `0x105` | `00000000` | 🟦 dipakai | x | 6 dari 8 (address) 🔒 |
| 📘 stack | `0x106` | `00000000` | 🟦 dipakai | x | 7 dari 8 (address) 🔒 |
| 📘 stack | `0x107` | `00000000` | 🟦 dipakai | x | 8 dari 8 (address) 🔒 |
| 📘 stack | `0x108` | `00000000` | 🟨 dipakai | **p = address 0x500** | 1 dari 8 (address) |
| 📘 stack | `0x109` | `00000101` | 🟨 dipakai | p | 2 dari 8 (address) |
| 📘 stack | `0x10A` | `00000000` | 🟨 dipakai | p | 3 dari 8 (address) 🔒 |
| 📘 stack | `0x10B` | `00000000` | 🟨 dipakai | p | 4 dari 8 (address) 🔒 |
| 📘 stack | `0x10C` | `00000000` | 🟨 dipakai | p | 5 dari 8 (address) 🔒 |
| 📘 stack | `0x10D` | `00000000` | 🟨 dipakai | p | 6 dari 8 (address) 🔒 |
| 📘 stack | `0x10E` | `00000000` | 🟨 dipakai | p | 7 dari 8 (address) 🔒 |
| 📘 stack | `0x10F` | `00000000` | 🟨 dipakai | p | 8 dari 8 (address) 🔒 |
| ... | | | | | |
| 📦 heap | `0x500` | `00000001` | 🟪 dipakai | **Length = 1** | 1 dari 4 (int) |
| 📦 heap | `0x501` | `00000000` | 🟪 dipakai | Length | 2 dari 4 (int) 🔒 |
| 📦 heap | `0x502` | `00000000` | 🟪 dipakai | Length | 3 dari 4 (int) 🔒 |
| 📦 heap | `0x503` | `00000000` | 🟪 dipakai | Length | 4 dari 4 (int) 🔒 |
| 📦 heap | `0x504` | `00000100` | 🟥 berubah | **[0] = 4** | 1 dari 4 (int) |
| 📦 heap | `0x505` | `00000000` | 🟥 berubah | [0] | 2 dari 4 (int) 🔒 |
| 📦 heap | `0x506` | `00000000` | 🟥 berubah | [0] | 3 dari 4 (int) 🔒 |
| 📦 heap | `0x507` | `00000000` | 🟥 berubah | [0] | 4 dari 4 (int) 🔒 |

### Langkah 4: `Ubah` selesai

`p` menjadi free. Perubahan di heap tetap ada, jadi `x[0]` sekarang 4.

| Area&emsp;&emsp; | Address&emsp;&emsp; | Value&emsp;&emsp;&emsp;&emsp; | Status&emsp;&emsp; | Milik&emsp;&emsp; | Byte ke-&emsp;&emsp; |
|:---|:---|:---|:---|:---|:---|
| 📘 stack | `0x100` | `00000000` | 🟦 dipakai | **x = address 0x500** | 1 dari 8 (address) |
| 📘 stack | `0x101` | `00000101` | 🟦 dipakai | x | 2 dari 8 (address) |
| 📘 stack | `0x102` | `00000000` | 🟦 dipakai | x | 3 dari 8 (address) 🔒 |
| 📘 stack | `0x103` | `00000000` | 🟦 dipakai | x | 4 dari 8 (address) 🔒 |
| 📘 stack | `0x104` | `00000000` | 🟦 dipakai | x | 5 dari 8 (address) 🔒 |
| 📘 stack | `0x105` | `00000000` | 🟦 dipakai | x | 6 dari 8 (address) 🔒 |
| 📘 stack | `0x106` | `00000000` | 🟦 dipakai | x | 7 dari 8 (address) 🔒 |
| 📘 stack | `0x107` | `00000000` | 🟦 dipakai | x | 8 dari 8 (address) 🔒 |
| 📘 stack | `0x108` | `00000000` | 🟩 free | **sisa dari p (garbage value)** |  |
| 📘 stack | `0x109` | `00000101` | 🟩 free | sisa dari p |  |
| 📘 stack | `0x10A` | `00000000` | 🟩 free | sisa dari p |  |
| 📘 stack | `0x10B` | `00000000` | 🟩 free | sisa dari p |  |
| 📘 stack | `0x10C` | `00000000` | 🟩 free | sisa dari p |  |
| 📘 stack | `0x10D` | `00000000` | 🟩 free | sisa dari p |  |
| 📘 stack | `0x10E` | `00000000` | 🟩 free | sisa dari p |  |
| 📘 stack | `0x10F` | `00000000` | 🟩 free | sisa dari p |  |
| ... | | | | | |
| 📦 heap | `0x500` | `00000001` | 🟪 dipakai | **Length = 1** | 1 dari 4 (int) |
| 📦 heap | `0x501` | `00000000` | 🟪 dipakai | Length | 2 dari 4 (int) 🔒 |
| 📦 heap | `0x502` | `00000000` | 🟪 dipakai | Length | 3 dari 4 (int) 🔒 |
| 📦 heap | `0x503` | `00000000` | 🟪 dipakai | Length | 4 dari 4 (int) 🔒 |
| 📦 heap | `0x504` | `00000100` | 🟧 dipakai | **[0] = 4** | 1 dari 4 (int) |
| 📦 heap | `0x505` | `00000000` | 🟧 dipakai | [0] | 2 dari 4 (int) 🔒 |
| 📦 heap | `0x506` | `00000000` | 🟧 dipakai | [0] | 3 dari 4 (int) 🔒 |
| 📦 heap | `0x507` | `00000000` | 🟧 dipakai | [0] | 4 dari 4 (int) 🔒 |

## Kalau di dalam method memakai `new`

```csharp
int[] x = { 1 };
Ganti(x);
Console.WriteLine(x[0]);  // tetap 1

void Ganti(int[] p)
{
    p = new int[] { 4 };
}
```

Yang berganti hanya address di `p`. Isi `x` tidak berubah, jadi `x` tetap menunjuk ke array lama.

## Yang perlu diingat

- Mengirim ke method = menyalin isi variable.
- Method bisa mengubah **isi** array atau object milik pemanggil.
- Method tidak bisa mengganti **variable** milik pemanggil, kecuali memakai `ref`.

## Definisi (untuk interview)

- **Pass by value** adalah pengiriman argumen dengan menyalin isi variable ke parameter. Ini cara bawaan C#, juga untuk reference type (yang disalin adalah reference-nya).
  - *English:* **Pass by value** means passing an argument by copying the variable's contents into the parameter. This is the default in C#, even for reference types (the reference itself is copied).
- **Pass by reference** adalah pengiriman variable itu sendiri, sehingga method bisa menggantinya. Di C# memakai `ref`, `out`, atau `in` (`in` hanya untuk dibaca).
  - *English:* **Pass by reference** means passing the variable itself, so the method can replace its value. In C#, this uses `ref`, `out`, or `in` (`in` is read-only).

---

[Sebelumnya](13-null.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](15-stack-overflow.md)
