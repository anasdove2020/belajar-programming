# 6.9 Array String

> **Ibaratnya:** Seperti daftar alamat. Daftarnya tidak berisi orangnya, hanya alamat setiap orang.

"Value" dari sebuah string adalah address. Jadi **array string berisi deretan address**.

```csharp
string[] x = { "A", "B" };     // Langkah 1
```

```
STACK              HEAP (array)                HEAP (string)
x [ 0x500 ] ---->  0x500: Length = 2
                   x[0] [ 0x514 ] ---------->  0x514: "A"
                   x[1] [ 0x51A ] ---------->  0x51A: "B"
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
| 📦 heap | `0x51C` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x51D` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x51E` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x51F` | `????????` | 🟩 free |  |  |

### Langkah 1: `string[] x = { "A", "B" };`

- Array: 4 (Length) + 2 address x 8 = 20 byte
- Tiap string: 4 (Length) + 1 x 2 = 6 byte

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
| ... | | | | | |
| 📦 heap | `0x500` | `00000010` | 🟪 dipakai | **Length array = 2** | 1 dari 4 (int) |
| 📦 heap | `0x501` | `00000000` | 🟪 dipakai | Length array | 2 dari 4 (int) 🔒 |
| 📦 heap | `0x502` | `00000000` | 🟪 dipakai | Length array | 3 dari 4 (int) 🔒 |
| 📦 heap | `0x503` | `00000000` | 🟪 dipakai | Length array | 4 dari 4 (int) 🔒 |
| 📦 heap | `0x504` | `00010100` | 🟧 dipakai | **x[0] = address 0x514** | 1 dari 8 (address) |
| 📦 heap | `0x505` | `00000101` | 🟧 dipakai | x[0] | 2 dari 8 (address) |
| 📦 heap | `0x506` | `00000000` | 🟧 dipakai | x[0] | 3 dari 8 (address) 🔒 |
| 📦 heap | `0x507` | `00000000` | 🟧 dipakai | x[0] | 4 dari 8 (address) 🔒 |
| 📦 heap | `0x508` | `00000000` | 🟧 dipakai | x[0] | 5 dari 8 (address) 🔒 |
| 📦 heap | `0x509` | `00000000` | 🟧 dipakai | x[0] | 6 dari 8 (address) 🔒 |
| 📦 heap | `0x50A` | `00000000` | 🟧 dipakai | x[0] | 7 dari 8 (address) 🔒 |
| 📦 heap | `0x50B` | `00000000` | 🟧 dipakai | x[0] | 8 dari 8 (address) 🔒 |
| 📦 heap | `0x50C` | `00011010` | 🟧 dipakai | **x[1] = address 0x51A** | 1 dari 8 (address) |
| 📦 heap | `0x50D` | `00000101` | 🟧 dipakai | x[1] | 2 dari 8 (address) |
| 📦 heap | `0x50E` | `00000000` | 🟧 dipakai | x[1] | 3 dari 8 (address) 🔒 |
| 📦 heap | `0x50F` | `00000000` | 🟧 dipakai | x[1] | 4 dari 8 (address) 🔒 |
| 📦 heap | `0x510` | `00000000` | 🟧 dipakai | x[1] | 5 dari 8 (address) 🔒 |
| 📦 heap | `0x511` | `00000000` | 🟧 dipakai | x[1] | 6 dari 8 (address) 🔒 |
| 📦 heap | `0x512` | `00000000` | 🟧 dipakai | x[1] | 7 dari 8 (address) 🔒 |
| 📦 heap | `0x513` | `00000000` | 🟧 dipakai | x[1] | 8 dari 8 (address) 🔒 |
| 📦 heap | `0x514` | `00000001` | 🟪 dipakai | **Length "A" = 1** | 1 dari 4 (int) |
| 📦 heap | `0x515` | `00000000` | 🟪 dipakai | Length "A" | 2 dari 4 (int) 🔒 |
| 📦 heap | `0x516` | `00000000` | 🟪 dipakai | Length "A" | 3 dari 4 (int) 🔒 |
| 📦 heap | `0x517` | `00000000` | 🟪 dipakai | Length "A" | 4 dari 4 (int) 🔒 |
| 📦 heap | `0x518` | `01000001` | 🟫 dipakai | **'A' (65)** | 1 dari 2 (char) |
| 📦 heap | `0x519` | `00000000` | 🟫 dipakai | 'A' | 2 dari 2 (char) 🔒 |
| 📦 heap | `0x51A` | `00000001` | 🟪 dipakai | **Length "B" = 1** | 1 dari 4 (int) |
| 📦 heap | `0x51B` | `00000000` | 🟪 dipakai | Length "B" | 2 dari 4 (int) 🔒 |
| 📦 heap | `0x51C` | `00000000` | 🟪 dipakai | Length "B" | 3 dari 4 (int) 🔒 |
| 📦 heap | `0x51D` | `00000000` | 🟪 dipakai | Length "B" | 4 dari 4 (int) 🔒 |
| 📦 heap | `0x51E` | `01000010` | 🟫 dipakai | **'B' (66)** | 1 dari 2 (char) |
| 📦 heap | `0x51F` | `00000000` | 🟫 dipakai | 'B' | 2 dari 2 (char) 🔒 |

## Kenapa isinya address, bukan tulisannya langsung?

Isi array harus berukuran sama supaya letaknya bisa dihitung. Panjang tulisan berbeda-beda, sedangkan address selalu 8 byte.

Contoh `{ "budi", "ani", "choirul" }`:

| Isi&emsp;&emsp;&emsp; | Ukuran di dalam array&emsp;&emsp; | Ukuran tulisannya |
|:---|:---|:---|
| "budi" | 8 byte | 4 + 4 x 2 = 12 byte |
| "ani" | 8 byte | 4 + 3 x 2 = 10 byte |
| "choirul" | 8 byte | 4 + 7 x 2 = 18 byte |

## Address bisa ada di stack maupun heap

Yang menentukan bukan areanya, tetapi tipenya:

| Isi array&emsp;&emsp; | Yang tersimpan di dalamnya |
|:---|:---|
| `int[]` | value |
| `string[]` | address |

## Yang perlu diingat

- `x[1] = "C";` boleh: yang diubah adalah address di array, bukan tulisan "B".
- Address bisa berantai: stack ke heap, lalu heap ke heap.

## Definisi (untuk interview)

- **Array of reference type** adalah array yang elemennya berisi reference, bukan object-nya langsung. Pada `string[]`, setiap elemen menunjuk ke object string di heap, atau berisi `null`.
  - *English:* An **array of a reference type** is an array whose elements contain references, not the objects themselves. In a `string[]`, each element refers to a string object on the heap, or is `null`.

---

[Sebelumnya](08-string-immutable.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](10-class-dan-object.md)
