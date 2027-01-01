# 6.3 Kenapa Array Menyimpan Address?

> **Ibaratnya:** Lebih mudah memberi alamat gudang daripada membawa seluruh isi gudangnya.

Jawaban singkat: **array bisa berukuran berapa saja, tetapi tempat variable harus tetap.**

```csharp
int[] x = { 1, 2 };            // Langkah 1
int umur = 4;                  // Langkah 2
x = new int[] { 1, 2, 3 };     // Langkah 3
```

🔒 = isinya 0, tetapi address itu sudah di-allocate karena tipe datanya. `????????` = garbage value.

---

## Versi 1: value disimpan langsung di `x`

Ini hanya andai-andai. C# tidak bekerja seperti ini. Length tidak ada di sini karena yang diandaikan hanya value-nya.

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

### Langkah 1: `int[] x = { 1, 2 };`

| Area&emsp;&emsp; | Address&emsp;&emsp; | Value&emsp;&emsp;&emsp;&emsp; | Status&emsp;&emsp;&emsp; | Milik&emsp;&emsp;&emsp; | Byte ke-&emsp;&emsp; |
|:---|:---|:---|:---|:---|:---|
| 📘 stack | `0x100` | `00000001` | 🟦 dipakai | **x[0] = 1** | 1 dari 4 (int) |
| 📘 stack | `0x101` | `00000000` | 🟦 dipakai | x[0] | 2 dari 4 (int) 🔒 |
| 📘 stack | `0x102` | `00000000` | 🟦 dipakai | x[0] | 3 dari 4 (int) 🔒 |
| 📘 stack | `0x103` | `00000000` | 🟦 dipakai | x[0] | 4 dari 4 (int) 🔒 |
| 📘 stack | `0x104` | `00000010` | 🟦 dipakai | **x[1] = 2** | 1 dari 4 (int) |
| 📘 stack | `0x105` | `00000000` | 🟦 dipakai | x[1] | 2 dari 4 (int) 🔒 |
| 📘 stack | `0x106` | `00000000` | 🟦 dipakai | x[1] | 3 dari 4 (int) 🔒 |
| 📘 stack | `0x107` | `00000000` | 🟦 dipakai | x[1] | 4 dari 4 (int) 🔒 |
| 📘 stack | `0x108` | `????????` | 🟩 free |  |  |
| 📘 stack | `0x109` | `????????` | 🟩 free |  |  |
| 📘 stack | `0x10A` | `????????` | 🟩 free |  |  |
| 📘 stack | `0x10B` | `????????` | 🟩 free |  |  |

### Langkah 2: `int umur = 4;`

| Area&emsp;&emsp; | Address&emsp;&emsp; | Value&emsp;&emsp;&emsp;&emsp; | Status&emsp;&emsp;&emsp; | Milik&emsp;&emsp;&emsp; | Byte ke-&emsp;&emsp; |
|:---|:---|:---|:---|:---|:---|
| 📘 stack | `0x100` | `00000001` | 🟦 dipakai | **x[0] = 1** | 1 dari 4 (int) |
| 📘 stack | `0x101` | `00000000` | 🟦 dipakai | x[0] | 2 dari 4 (int) 🔒 |
| 📘 stack | `0x102` | `00000000` | 🟦 dipakai | x[0] | 3 dari 4 (int) 🔒 |
| 📘 stack | `0x103` | `00000000` | 🟦 dipakai | x[0] | 4 dari 4 (int) 🔒 |
| 📘 stack | `0x104` | `00000010` | 🟦 dipakai | **x[1] = 2** | 1 dari 4 (int) |
| 📘 stack | `0x105` | `00000000` | 🟦 dipakai | x[1] | 2 dari 4 (int) 🔒 |
| 📘 stack | `0x106` | `00000000` | 🟦 dipakai | x[1] | 3 dari 4 (int) 🔒 |
| 📘 stack | `0x107` | `00000000` | 🟦 dipakai | x[1] | 4 dari 4 (int) 🔒 |
| 📘 stack | `0x108` | `00000100` | 🟨 dipakai | **umur = 4** | 1 dari 4 (int) |
| 📘 stack | `0x109` | `00000000` | 🟨 dipakai | umur | 2 dari 4 (int) 🔒 |
| 📘 stack | `0x10A` | `00000000` | 🟨 dipakai | umur | 3 dari 4 (int) 🔒 |
| 📘 stack | `0x10B` | `00000000` | 🟨 dipakai | umur | 4 dari 4 (int) 🔒 |

### Langkah 3: `x = new int[] { 1, 2, 3 };`

Array harus berjejer, jadi `x[2]` harus di `0x108`. Address itu milik `umur`.

| Area&emsp;&emsp; | Address&emsp;&emsp; | Value&emsp;&emsp;&emsp;&emsp; | Status&emsp;&emsp;&emsp; | Milik&emsp;&emsp;&emsp; | Byte ke-&emsp;&emsp; |
|:---|:---|:---|:---|:---|:---|
| 📘 stack | `0x100` | `00000001` | 🟦 dipakai | **x[0] = 1** | 1 dari 4 (int) |
| 📘 stack | `0x101` | `00000000` | 🟦 dipakai | x[0] | 2 dari 4 (int) 🔒 |
| 📘 stack | `0x102` | `00000000` | 🟦 dipakai | x[0] | 3 dari 4 (int) 🔒 |
| 📘 stack | `0x103` | `00000000` | 🟦 dipakai | x[0] | 4 dari 4 (int) 🔒 |
| 📘 stack | `0x104` | `00000010` | 🟦 dipakai | **x[1] = 2** | 1 dari 4 (int) |
| 📘 stack | `0x105` | `00000000` | 🟦 dipakai | x[1] | 2 dari 4 (int) 🔒 |
| 📘 stack | `0x106` | `00000000` | 🟦 dipakai | x[1] | 3 dari 4 (int) 🔒 |
| 📘 stack | `0x107` | `00000000` | 🟦 dipakai | x[1] | 4 dari 4 (int) 🔒 |
| 📘 stack | `0x108` | `00000011` | 🟥 bentrok | **x[2] = 3, menimpa umur** | 1 dari 4 (int) |
| 📘 stack | `0x109` | `00000000` | 🟥 bentrok | x[2], menimpa umur | 2 dari 4 (int) 🔒 |
| 📘 stack | `0x10A` | `00000000` | 🟥 bentrok | x[2], menimpa umur | 3 dari 4 (int) 🔒 |
| 📘 stack | `0x10B` | `00000000` | 🟥 bentrok | x[2], menimpa umur | 4 dari 4 (int) 🔒 |

**Hasilnya:** `umur` terbaca 3, padahal seharusnya 4. Rusak.

---

## Versi 2: `x` menyimpan address (C# yang asli)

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
| 📦 heap | `0x50C` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x50D` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x50E` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x50F` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x510` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x511` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x512` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x513` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x514` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x515` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x516` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x517` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x518` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x519` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x51A` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x51B` | `????????` | 🟩 free |  |  |

### Langkah 1: `int[] x = { 1, 2 };`

Isi array ditaruh di `0x500`. Variable `x` berisi address itu.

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
| ... | | | | | |
| 📦 heap | `0x500` | `00000010` | 🟪 dipakai | **Length = 2** | 1 dari 4 (int) |
| 📦 heap | `0x501` | `00000000` | 🟪 dipakai | Length | 2 dari 4 (int) 🔒 |
| 📦 heap | `0x502` | `00000000` | 🟪 dipakai | Length | 3 dari 4 (int) 🔒 |
| 📦 heap | `0x503` | `00000000` | 🟪 dipakai | Length | 4 dari 4 (int) 🔒 |
| 📦 heap | `0x504` | `00000001` | 🟧 dipakai | **x[0] = 1** | 1 dari 4 (int) |
| 📦 heap | `0x505` | `00000000` | 🟧 dipakai | x[0] | 2 dari 4 (int) 🔒 |
| 📦 heap | `0x506` | `00000000` | 🟧 dipakai | x[0] | 3 dari 4 (int) 🔒 |
| 📦 heap | `0x507` | `00000000` | 🟧 dipakai | x[0] | 4 dari 4 (int) 🔒 |
| 📦 heap | `0x508` | `00000010` | 🟧 dipakai | **x[1] = 2** | 1 dari 4 (int) |
| 📦 heap | `0x509` | `00000000` | 🟧 dipakai | x[1] | 2 dari 4 (int) 🔒 |
| 📦 heap | `0x50A` | `00000000` | 🟧 dipakai | x[1] | 3 dari 4 (int) 🔒 |
| 📦 heap | `0x50B` | `00000000` | 🟧 dipakai | x[1] | 4 dari 4 (int) 🔒 |
| 📦 heap | `0x50C` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x50D` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x50E` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x50F` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x510` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x511` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x512` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x513` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x514` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x515` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x516` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x517` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x518` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x519` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x51A` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x51B` | `????????` | 🟩 free |  |  |

### Langkah 2: `int umur = 4;`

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
| 📘 stack | `0x108` | `00000100` | 🟨 dipakai | **umur = 4** | 1 dari 4 (int) |
| 📘 stack | `0x109` | `00000000` | 🟨 dipakai | umur | 2 dari 4 (int) 🔒 |
| 📘 stack | `0x10A` | `00000000` | 🟨 dipakai | umur | 3 dari 4 (int) 🔒 |
| 📘 stack | `0x10B` | `00000000` | 🟨 dipakai | umur | 4 dari 4 (int) 🔒 |
| ... | | | | | |
| 📦 heap | `0x500` | `00000010` | 🟪 dipakai | **Length = 2** | 1 dari 4 (int) |
| 📦 heap | `0x501` | `00000000` | 🟪 dipakai | Length | 2 dari 4 (int) 🔒 |
| 📦 heap | `0x502` | `00000000` | 🟪 dipakai | Length | 3 dari 4 (int) 🔒 |
| 📦 heap | `0x503` | `00000000` | 🟪 dipakai | Length | 4 dari 4 (int) 🔒 |
| 📦 heap | `0x504` | `00000001` | 🟧 dipakai | **x[0] = 1** | 1 dari 4 (int) |
| 📦 heap | `0x505` | `00000000` | 🟧 dipakai | x[0] | 2 dari 4 (int) 🔒 |
| 📦 heap | `0x506` | `00000000` | 🟧 dipakai | x[0] | 3 dari 4 (int) 🔒 |
| 📦 heap | `0x507` | `00000000` | 🟧 dipakai | x[0] | 4 dari 4 (int) 🔒 |
| 📦 heap | `0x508` | `00000010` | 🟧 dipakai | **x[1] = 2** | 1 dari 4 (int) |
| 📦 heap | `0x509` | `00000000` | 🟧 dipakai | x[1] | 2 dari 4 (int) 🔒 |
| 📦 heap | `0x50A` | `00000000` | 🟧 dipakai | x[1] | 3 dari 4 (int) 🔒 |
| 📦 heap | `0x50B` | `00000000` | 🟧 dipakai | x[1] | 4 dari 4 (int) 🔒 |
| 📦 heap | `0x50C` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x50D` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x50E` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x50F` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x510` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x511` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x512` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x513` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x514` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x515` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x516` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x517` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x518` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x519` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x51A` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x51B` | `????????` | 🟩 free |  |  |

### Langkah 3: `x = new int[] { 1, 2, 3 };`

`new` membuat array baru di address yang free, yaitu `0x50C`. Lalu isi `x` diganti.

| Area&emsp;&emsp; | Address&emsp;&emsp; | Value&emsp;&emsp;&emsp;&emsp; | Status&emsp;&emsp;&emsp; | Milik&emsp;&emsp;&emsp; | Byte ke-&emsp;&emsp; |
|:---|:---|:---|:---|:---|:---|
| 📘 stack | `0x100` | `00001100` | 🟦 dipakai | **x = address 0x50C** | 1 dari 8 (address) |
| 📘 stack | `0x101` | `00000101` | 🟦 dipakai | x | 2 dari 8 (address) |
| 📘 stack | `0x102` | `00000000` | 🟦 dipakai | x | 3 dari 8 (address) 🔒 |
| 📘 stack | `0x103` | `00000000` | 🟦 dipakai | x | 4 dari 8 (address) 🔒 |
| 📘 stack | `0x104` | `00000000` | 🟦 dipakai | x | 5 dari 8 (address) 🔒 |
| 📘 stack | `0x105` | `00000000` | 🟦 dipakai | x | 6 dari 8 (address) 🔒 |
| 📘 stack | `0x106` | `00000000` | 🟦 dipakai | x | 7 dari 8 (address) 🔒 |
| 📘 stack | `0x107` | `00000000` | 🟦 dipakai | x | 8 dari 8 (address) 🔒 |
| 📘 stack | `0x108` | `00000100` | 🟨 dipakai | **umur = 4** | 1 dari 4 (int) |
| 📘 stack | `0x109` | `00000000` | 🟨 dipakai | umur | 2 dari 4 (int) 🔒 |
| 📘 stack | `0x10A` | `00000000` | 🟨 dipakai | umur | 3 dari 4 (int) 🔒 |
| 📘 stack | `0x10B` | `00000000` | 🟨 dipakai | umur | 4 dari 4 (int) 🔒 |
| ... | | | | | |
| 📦 heap | `0x500` | `00000010` | ⬜ array lama | **Length = 2** | 1 dari 4 (int) |
| 📦 heap | `0x501` | `00000000` | ⬜ array lama | Length | 2 dari 4 (int) 🔒 |
| 📦 heap | `0x502` | `00000000` | ⬜ array lama | Length | 3 dari 4 (int) 🔒 |
| 📦 heap | `0x503` | `00000000` | ⬜ array lama | Length | 4 dari 4 (int) 🔒 |
| 📦 heap | `0x504` | `00000001` | ⬜ array lama | **[0] = 1** | 1 dari 4 (int) |
| 📦 heap | `0x505` | `00000000` | ⬜ array lama | [0] | 2 dari 4 (int) 🔒 |
| 📦 heap | `0x506` | `00000000` | ⬜ array lama | [0] | 3 dari 4 (int) 🔒 |
| 📦 heap | `0x507` | `00000000` | ⬜ array lama | [0] | 4 dari 4 (int) 🔒 |
| 📦 heap | `0x508` | `00000010` | ⬜ array lama | **[1] = 2** | 1 dari 4 (int) |
| 📦 heap | `0x509` | `00000000` | ⬜ array lama | [1] | 2 dari 4 (int) 🔒 |
| 📦 heap | `0x50A` | `00000000` | ⬜ array lama | [1] | 3 dari 4 (int) 🔒 |
| 📦 heap | `0x50B` | `00000000` | ⬜ array lama | [1] | 4 dari 4 (int) 🔒 |
| 📦 heap | `0x50C` | `00000011` | 🟪 dipakai | **Length = 3** | 1 dari 4 (int) |
| 📦 heap | `0x50D` | `00000000` | 🟪 dipakai | Length | 2 dari 4 (int) 🔒 |
| 📦 heap | `0x50E` | `00000000` | 🟪 dipakai | Length | 3 dari 4 (int) 🔒 |
| 📦 heap | `0x50F` | `00000000` | 🟪 dipakai | Length | 4 dari 4 (int) 🔒 |
| 📦 heap | `0x510` | `00000001` | 🟧 dipakai | **x[0] = 1** | 1 dari 4 (int) |
| 📦 heap | `0x511` | `00000000` | 🟧 dipakai | x[0] | 2 dari 4 (int) 🔒 |
| 📦 heap | `0x512` | `00000000` | 🟧 dipakai | x[0] | 3 dari 4 (int) 🔒 |
| 📦 heap | `0x513` | `00000000` | 🟧 dipakai | x[0] | 4 dari 4 (int) 🔒 |
| 📦 heap | `0x514` | `00000010` | 🟧 dipakai | **x[1] = 2** | 1 dari 4 (int) |
| 📦 heap | `0x515` | `00000000` | 🟧 dipakai | x[1] | 2 dari 4 (int) 🔒 |
| 📦 heap | `0x516` | `00000000` | 🟧 dipakai | x[1] | 3 dari 4 (int) 🔒 |
| 📦 heap | `0x517` | `00000000` | 🟧 dipakai | x[1] | 4 dari 4 (int) 🔒 |
| 📦 heap | `0x518` | `00000011` | 🟧 dipakai | **x[2] = 3** | 1 dari 4 (int) |
| 📦 heap | `0x519` | `00000000` | 🟧 dipakai | x[2] | 2 dari 4 (int) 🔒 |
| 📦 heap | `0x51A` | `00000000` | 🟧 dipakai | x[2] | 3 dari 4 (int) 🔒 |
| 📦 heap | `0x51B` | `00000000` | 🟧 dipakai | x[2] | 4 dari 4 (int) 🔒 |

**Hasilnya:** `umur` tetap 4. Aman. Array lama masih ada di RAM, tetapi tidak ditunjuk `x` lagi.

---

## Alasan kedua: hemat

Menyalin address hanya 8 byte. Menyalin 1 juta `int` butuh 4.000.000 byte.

## Kenapa address 8 byte?

Supaya bisa menunjuk ke address mana pun. 4 byte hanya cukup untuk 4 GB. Program 64-bit memakai address 8 byte, dan program 32-bit memakai 4 byte.

## Yang perlu diingat

- Ukuran array bebas, ukuran address tetap.
- `new` membuat array baru. Yang lama tidak ditimpa.

## Definisi (untuk interview)

- **Reference** adalah nilai yang menunjuk ke lokasi sebuah object di memori. Ukurannya tetap (8 byte di program 64 bit), berapa pun besar object-nya.
  - *English:* A **reference** is a value that points to the location of an object in memory. Its size is fixed (8 bytes in a 64-bit program), no matter how large the object is.
- **Dynamic memory allocation** adalah pemesanan memori saat program berjalan, sehingga ukurannya tidak harus diketahui saat kode ditulis.
  - *English:* **Dynamic memory allocation** is the allocation of memory while a program is running, so the size does not have to be known when the code is written.

---

[Sebelumnya](02-value-type-dan-reference-type.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](04-stack-dan-heap.md)
