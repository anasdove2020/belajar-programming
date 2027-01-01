# 6.2 Value Type dan Reference Type

> **Ibaratnya:** Value type seperti memberi fotokopi. Reference type seperti memberi alamat: dua orang dengan alamat yang sama akan datang ke tempat yang sama.

Tanda `=` selalu **menyalin isi variable**. Yang berbeda adalah apa isinya:

| Jenis&emsp;&emsp;&emsp; | Isi variable&emsp;&emsp;&emsp; | Contoh tipe |
|:---|:---|:---|
| **Value type** | value-nya langsung | `int`, `double`, `decimal`, `char`, `bool` |
| **Reference type** | address | array, `string`, class |

Jenis ini ditentukan oleh tipenya dan tidak bisa diganti.

## Value type: hasilnya terpisah

```csharp
int a = 1;
int b = a;
b = 3;        // a tetap 1
```

## Reference type: menunjuk ke tempat yang sama

```csharp
int[] x = { 1, 2 };    // Langkah 1
int[] y = x;           // Langkah 2
y[0] = 4;              // Langkah 3
```

🔒 = isinya 0, tetapi address itu sudah di-allocate karena tipe datanya. `????????` = garbage value.

### Langkah 0: belum ada variable

| Area&emsp;&emsp; | Address&emsp;&emsp; | Value&emsp;&emsp;&emsp;&emsp; | Status&emsp;&emsp;&emsp; | Milik&emsp;&emsp;&emsp; | Byte ke-&emsp;&emsp; |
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
| 📦 heap | `0x508` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x509` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x50A` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x50B` | `????????` | 🟩 free |  |  |

### Langkah 1: `int[] x = { 1, 2 };`

| Area&emsp;&emsp; | Address&emsp;&emsp; | Value&emsp;&emsp;&emsp;&emsp; | Status&emsp;&emsp;&emsp; | Milik&emsp;&emsp;&emsp; | Byte ke-&emsp;&emsp; |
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
| 📦 heap | `0x500` | `00000010` | 🟪 dipakai | **Length = 2** | 1 dari 4 (int) |
| 📦 heap | `0x501` | `00000000` | 🟪 dipakai | Length | 2 dari 4 (int) 🔒 |
| 📦 heap | `0x502` | `00000000` | 🟪 dipakai | Length | 3 dari 4 (int) 🔒 |
| 📦 heap | `0x503` | `00000000` | 🟪 dipakai | Length | 4 dari 4 (int) 🔒 |
| 📦 heap | `0x504` | `00000001` | 🟧 dipakai | **[0] = 1** | 1 dari 4 (int) |
| 📦 heap | `0x505` | `00000000` | 🟧 dipakai | [0] | 2 dari 4 (int) 🔒 |
| 📦 heap | `0x506` | `00000000` | 🟧 dipakai | [0] | 3 dari 4 (int) 🔒 |
| 📦 heap | `0x507` | `00000000` | 🟧 dipakai | [0] | 4 dari 4 (int) 🔒 |
| 📦 heap | `0x508` | `00000010` | 🟧 dipakai | **[1] = 2** | 1 dari 4 (int) |
| 📦 heap | `0x509` | `00000000` | 🟧 dipakai | [1] | 2 dari 4 (int) 🔒 |
| 📦 heap | `0x50A` | `00000000` | 🟧 dipakai | [1] | 3 dari 4 (int) 🔒 |
| 📦 heap | `0x50B` | `00000000` | 🟧 dipakai | [1] | 4 dari 4 (int) 🔒 |

### Langkah 2: `int[] y = x;`

Yang disalin adalah isi `x`, yaitu address. Isi array-nya tetap hanya satu.

| Area&emsp;&emsp; | Address&emsp;&emsp; | Value&emsp;&emsp;&emsp;&emsp; | Status&emsp;&emsp;&emsp; | Milik&emsp;&emsp;&emsp; | Byte ke-&emsp;&emsp; |
|:---|:---|:---|:---|:---|:---|
| 📘 stack | `0x100` | `00000000` | 🟦 dipakai | **x = address 0x500** | 1 dari 8 (address) |
| 📘 stack | `0x101` | `00000101` | 🟦 dipakai | x | 2 dari 8 (address) |
| 📘 stack | `0x102` | `00000000` | 🟦 dipakai | x | 3 dari 8 (address) 🔒 |
| 📘 stack | `0x103` | `00000000` | 🟦 dipakai | x | 4 dari 8 (address) 🔒 |
| 📘 stack | `0x104` | `00000000` | 🟦 dipakai | x | 5 dari 8 (address) 🔒 |
| 📘 stack | `0x105` | `00000000` | 🟦 dipakai | x | 6 dari 8 (address) 🔒 |
| 📘 stack | `0x106` | `00000000` | 🟦 dipakai | x | 7 dari 8 (address) 🔒 |
| 📘 stack | `0x107` | `00000000` | 🟦 dipakai | x | 8 dari 8 (address) 🔒 |
| 📘 stack | `0x108` | `00000000` | 🟨 dipakai | **y = address 0x500** | 1 dari 8 (address) |
| 📘 stack | `0x109` | `00000101` | 🟨 dipakai | y | 2 dari 8 (address) |
| 📘 stack | `0x10A` | `00000000` | 🟨 dipakai | y | 3 dari 8 (address) 🔒 |
| 📘 stack | `0x10B` | `00000000` | 🟨 dipakai | y | 4 dari 8 (address) 🔒 |
| 📘 stack | `0x10C` | `00000000` | 🟨 dipakai | y | 5 dari 8 (address) 🔒 |
| 📘 stack | `0x10D` | `00000000` | 🟨 dipakai | y | 6 dari 8 (address) 🔒 |
| 📘 stack | `0x10E` | `00000000` | 🟨 dipakai | y | 7 dari 8 (address) 🔒 |
| 📘 stack | `0x10F` | `00000000` | 🟨 dipakai | y | 8 dari 8 (address) 🔒 |
| ... | | | | | |
| 📦 heap | `0x500` | `00000010` | 🟪 dipakai | **Length = 2** | 1 dari 4 (int) |
| 📦 heap | `0x501` | `00000000` | 🟪 dipakai | Length | 2 dari 4 (int) 🔒 |
| 📦 heap | `0x502` | `00000000` | 🟪 dipakai | Length | 3 dari 4 (int) 🔒 |
| 📦 heap | `0x503` | `00000000` | 🟪 dipakai | Length | 4 dari 4 (int) 🔒 |
| 📦 heap | `0x504` | `00000001` | 🟧 dipakai | **[0] = 1** | 1 dari 4 (int) |
| 📦 heap | `0x505` | `00000000` | 🟧 dipakai | [0] | 2 dari 4 (int) 🔒 |
| 📦 heap | `0x506` | `00000000` | 🟧 dipakai | [0] | 3 dari 4 (int) 🔒 |
| 📦 heap | `0x507` | `00000000` | 🟧 dipakai | [0] | 4 dari 4 (int) 🔒 |
| 📦 heap | `0x508` | `00000010` | 🟧 dipakai | **[1] = 2** | 1 dari 4 (int) |
| 📦 heap | `0x509` | `00000000` | 🟧 dipakai | [1] | 2 dari 4 (int) 🔒 |
| 📦 heap | `0x50A` | `00000000` | 🟧 dipakai | [1] | 3 dari 4 (int) 🔒 |
| 📦 heap | `0x50B` | `00000000` | 🟧 dipakai | [1] | 4 dari 4 (int) 🔒 |

### Langkah 3: `y[0] = 4;`

CPU membaca address di `y`, lalu mengubah value di sana.

| Area&emsp;&emsp; | Address&emsp;&emsp; | Value&emsp;&emsp;&emsp;&emsp; | Status&emsp;&emsp;&emsp; | Milik&emsp;&emsp;&emsp; | Byte ke-&emsp;&emsp; |
|:---|:---|:---|:---|:---|:---|
| 📘 stack | `0x100` | `00000000` | 🟦 dipakai | **x = address 0x500** | 1 dari 8 (address) |
| 📘 stack | `0x101` | `00000101` | 🟦 dipakai | x | 2 dari 8 (address) |
| 📘 stack | `0x102` | `00000000` | 🟦 dipakai | x | 3 dari 8 (address) 🔒 |
| 📘 stack | `0x103` | `00000000` | 🟦 dipakai | x | 4 dari 8 (address) 🔒 |
| 📘 stack | `0x104` | `00000000` | 🟦 dipakai | x | 5 dari 8 (address) 🔒 |
| 📘 stack | `0x105` | `00000000` | 🟦 dipakai | x | 6 dari 8 (address) 🔒 |
| 📘 stack | `0x106` | `00000000` | 🟦 dipakai | x | 7 dari 8 (address) 🔒 |
| 📘 stack | `0x107` | `00000000` | 🟦 dipakai | x | 8 dari 8 (address) 🔒 |
| 📘 stack | `0x108` | `00000000` | 🟨 dipakai | **y = address 0x500** | 1 dari 8 (address) |
| 📘 stack | `0x109` | `00000101` | 🟨 dipakai | y | 2 dari 8 (address) |
| 📘 stack | `0x10A` | `00000000` | 🟨 dipakai | y | 3 dari 8 (address) 🔒 |
| 📘 stack | `0x10B` | `00000000` | 🟨 dipakai | y | 4 dari 8 (address) 🔒 |
| 📘 stack | `0x10C` | `00000000` | 🟨 dipakai | y | 5 dari 8 (address) 🔒 |
| 📘 stack | `0x10D` | `00000000` | 🟨 dipakai | y | 6 dari 8 (address) 🔒 |
| 📘 stack | `0x10E` | `00000000` | 🟨 dipakai | y | 7 dari 8 (address) 🔒 |
| 📘 stack | `0x10F` | `00000000` | 🟨 dipakai | y | 8 dari 8 (address) 🔒 |
| ... | | | | | |
| 📦 heap | `0x500` | `00000010` | 🟪 dipakai | **Length = 2** | 1 dari 4 (int) |
| 📦 heap | `0x501` | `00000000` | 🟪 dipakai | Length | 2 dari 4 (int) 🔒 |
| 📦 heap | `0x502` | `00000000` | 🟪 dipakai | Length | 3 dari 4 (int) 🔒 |
| 📦 heap | `0x503` | `00000000` | 🟪 dipakai | Length | 4 dari 4 (int) 🔒 |
| 📦 heap | `0x504` | `00000100` | 🟧 dipakai | **[0] = 4, berubah** | 1 dari 4 (int) |
| 📦 heap | `0x505` | `00000000` | 🟧 dipakai | [0] | 2 dari 4 (int) 🔒 |
| 📦 heap | `0x506` | `00000000` | 🟧 dipakai | [0] | 3 dari 4 (int) 🔒 |
| 📦 heap | `0x507` | `00000000` | 🟧 dipakai | [0] | 4 dari 4 (int) 🔒 |
| 📦 heap | `0x508` | `00000010` | 🟧 dipakai | **[1] = 2** | 1 dari 4 (int) |
| 📦 heap | `0x509` | `00000000` | 🟧 dipakai | [1] | 2 dari 4 (int) 🔒 |
| 📦 heap | `0x50A` | `00000000` | 🟧 dipakai | [1] | 3 dari 4 (int) 🔒 |
| 📦 heap | `0x50B` | `00000000` | 🟧 dipakai | [1] | 4 dari 4 (int) 🔒 |

`x` juga menunjuk ke `0x500`, jadi `x[0]` sekarang **4**.

## Kalau ingin salinan sungguhan

```csharp
int[] y = x.ToArray();    // buat array baru, salin semua value-nya
y[0] = 4;                 // x[0] tetap 1
```

`y` tetap berisi address, tetapi address dari array yang lain.

## Kapan memakai yang mana?

- Ingin mengolah atau membaca data yang sama: salin address-nya saja. Cukup 8 byte.
- Ingin mengubah, tetapi yang lama masih dibutuhkan: pakai `ToArray()`.

`string` juga reference type, tetapi isinya tidak bisa diubah setelah dibuat, jadi kejutan ini tidak terjadi.

## Yang perlu diingat

- `=` menyalin isi variable: value atau address, tergantung tipenya.
- Dua variable dengan address yang sama melihat data yang sama.

## Definisi (untuk interview)

- **Value type** adalah tipe yang variable-nya langsung berisi datanya. Assignment menyalin seluruh datanya.
  - *English:* A **value type** is a type whose variable directly contains its data. Assignment copies all of the data.
- **Reference type** adalah tipe yang variable-nya berisi reference ke object. Assignment hanya menyalin reference-nya, sehingga dua variable bisa menunjuk ke object yang sama.
  - *English:* A **reference type** is a type whose variable contains a reference to an object. Assignment copies only the reference, so two variables can refer to the same object.

---

[Sebelumnya](01-array.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](03-kenapa-array-menyimpan-address.md)
