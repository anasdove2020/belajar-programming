# 6.1 Array

> **Ibaratnya:** Seperti tempat telur. Lubangnya berjejer, dan setiap lubang punya nomor.

Array adalah **satu nama untuk banyak value yang berjejer di memori**.

```csharp
int[] x = { 1, 2 };
```

- `int[]` artinya deretan `int`. Semua isinya harus bertipe sama.
- Angka di dalam `[ ]` disebut **index**, dan mulai dari **0**.
- `x[0]` adalah 1, `x[1]` adalah 2. `x[2]` error, karena isinya hanya 2.

## Array butuh dua tempat

1. Tempat untuk **variable `x`**: 8 byte, isinya address.
2. Tempat untuk **isi array**: Length (jumlah isi) dan semua value-nya.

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

`0x500` adalah **isi** dari `x`, sekaligus **letak** isi array. Itulah penghubungnya.

## Kenapa CPU bisa langsung lompat ke index mana pun?

Karena value-nya berjejer dan ukurannya sama, address-nya bisa **dihitung**:

```
isi x + 4 (Length) + (index x ukuran tipe)

x[1]  ->  0x500 + 4 + (1 x 4)  =  0x508
```

Jadi index ke-1 atau ke-1.000.000 sama cepatnya.

## Mengubah satu value

```csharp
x[1] = 4;      // Langkah 2
```

Yang dikerjakan CPU:

1. Baca `x` di stack. Isinya `0x500`.
2. Baca Length di `0x500`. Isinya 2, jadi index 1 boleh.
3. Hitung address: `0x500` + 4 (Length) + 1 x 4 = `0x508`.
4. Tulis 4 ke `0x508`. Value 2 yang lama tertimpa.

### Langkah 2: `x[1] = 4;`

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
| 📦 heap | `0x500` | `00000010` | 🟪 dipakai | **Length = 2** | 1 dari 4 (int) |
| 📦 heap | `0x501` | `00000000` | 🟪 dipakai | Length | 2 dari 4 (int) 🔒 |
| 📦 heap | `0x502` | `00000000` | 🟪 dipakai | Length | 3 dari 4 (int) 🔒 |
| 📦 heap | `0x503` | `00000000` | 🟪 dipakai | Length | 4 dari 4 (int) 🔒 |
| 📦 heap | `0x504` | `00000001` | 🟧 dipakai | **x[0] = 1** | 1 dari 4 (int) |
| 📦 heap | `0x505` | `00000000` | 🟧 dipakai | x[0] | 2 dari 4 (int) 🔒 |
| 📦 heap | `0x506` | `00000000` | 🟧 dipakai | x[0] | 3 dari 4 (int) 🔒 |
| 📦 heap | `0x507` | `00000000` | 🟧 dipakai | x[0] | 4 dari 4 (int) 🔒 |
| 📦 heap | `0x508` | `00000100` | 🟥 **berubah** | **x[1] = 4** | 1 dari 4 (int) |
| 📦 heap | `0x509` | `00000000` | 🟧 dipakai | x[1] | 2 dari 4 (int) 🔒 |
| 📦 heap | `0x50A` | `00000000` | 🟧 dipakai | x[1] | 3 dari 4 (int) 🔒 |
| 📦 heap | `0x50B` | `00000000` | 🟧 dipakai | x[1] | 4 dari 4 (int) 🔒 |

- **Stack tidak berubah.** `x` tetap berisi `0x500`.
- **Di heap, hanya `x[1]` yang berubah.**
- Tidak ada array baru, karena tidak memakai `new`.

## Hati-hati saat menghitung address

Address ditulis dalam hex, jadi angka yang ditambahkan harus diubah ke hex dulu. Contohnya `x[3]` pada array yang berisi 4 value:

```
4 (Length) + (3 x 4) = 16 desimal = 0x10

0x500 + 0x10 = 0x510      benar
0x516                     salah, 16 desimal langsung ditempel ke hex
```

Untuk 0 sampai 9 tulisannya sama. Mulai dari 10 sudah berbeda.

## Gunanya Length

- Menjawab `x.Length`.
- Menolak index yang melewati batas.

Contoh ini disederhanakan. C# yang asli menyimpan sedikit data lain di depan Length, misalnya penanda tipe.

## Yang perlu diingat

- Array = Length + value yang berjejer.
- Variable array berisi address, bukan value-nya.
- Index mulai dari 0.
- Setiap value di dalam array disebut **element**.

## Definisi (untuk interview)

- **Array** adalah struktur data berukuran tetap yang menyimpan elemen bertipe sama secara berurutan di memori, dan setiap elemennya diakses dengan index. Akses lewat index berjalan dalam waktu konstan, O(1).
  - *English:* An **array** is a fixed-size data structure that stores elements of the same type contiguously in memory, where each element is accessed by an index. Access by index takes constant time, O(1).
- **Element** adalah satu value di dalam array, yang diakses dengan index.
  - *English:* An **element** is a single value in an array, accessed by an index.

---

[Sebelumnya](../bab-05-tipe-data/11-bool.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](02-value-type-dan-reference-type.md)
