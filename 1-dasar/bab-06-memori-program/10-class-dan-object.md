# 6.10 Class dan Object

> **Ibaratnya:** Class seperti cetakan kue, object seperti kuenya. Satu cetakan bisa membuat banyak kue.

## Kenapa butuh class?

Seorang siswa punya umur, nilai, dan nama. Array tidak bisa menampungnya, karena isi array harus bertipe sama.

**Class** adalah tipe data buatan sendiri yang menggabungkan beberapa data:

```csharp
class Siswa
{
    public int umur;
    public int nilai;
}
```

`umur` dan `nilai` di sini disebut **field**.

| Istilah&emsp;&emsp; | Artinya |
|:---|:---|
| **Class** | rancangan, cukup ditulis satu kali |
| **Object** | wujud aslinya di heap, dibuat dengan `new`, bisa banyak |

## Membuat object

```csharp
Siswa budi = new Siswa();     // Langkah 1
budi.umur = 4;                // Langkah 2
budi.nilai = 3;               // Langkah 3
```

Tanda titik artinya "milik": `budi.umur` = umur milik budi.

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

### Langkah 1: `Siswa budi = new Siswa();`

`new` memesan tempat di heap dan mengisi semua field dengan 0.

| Area&emsp;&emsp; | Address&emsp;&emsp; | Value&emsp;&emsp;&emsp;&emsp; | Status&emsp;&emsp;&emsp; | Milik&emsp;&emsp;&emsp; | Byte ke-&emsp;&emsp; |
|:---|:---|:---|:---|:---|:---|
| 📘 stack | `0x100` | `00000000` | 🟦 dipakai | **budi = address 0x500** | 1 dari 8 (address) |
| 📘 stack | `0x101` | `00000101` | 🟦 dipakai | budi | 2 dari 8 (address) |
| 📘 stack | `0x102` | `00000000` | 🟦 dipakai | budi | 3 dari 8 (address) 🔒 |
| 📘 stack | `0x103` | `00000000` | 🟦 dipakai | budi | 4 dari 8 (address) 🔒 |
| 📘 stack | `0x104` | `00000000` | 🟦 dipakai | budi | 5 dari 8 (address) 🔒 |
| 📘 stack | `0x105` | `00000000` | 🟦 dipakai | budi | 6 dari 8 (address) 🔒 |
| 📘 stack | `0x106` | `00000000` | 🟦 dipakai | budi | 7 dari 8 (address) 🔒 |
| 📘 stack | `0x107` | `00000000` | 🟦 dipakai | budi | 8 dari 8 (address) 🔒 |
| ... | | | | | |
| 📦 heap | `0x500` | `00000000` | 🟧 dipakai | **umur = 0** | 1 dari 4 (int) |
| 📦 heap | `0x501` | `00000000` | 🟧 dipakai | umur | 2 dari 4 (int) 🔒 |
| 📦 heap | `0x502` | `00000000` | 🟧 dipakai | umur | 3 dari 4 (int) 🔒 |
| 📦 heap | `0x503` | `00000000` | 🟧 dipakai | umur | 4 dari 4 (int) 🔒 |
| 📦 heap | `0x504` | `00000000` | 🟨 dipakai | **nilai = 0** | 1 dari 4 (int) |
| 📦 heap | `0x505` | `00000000` | 🟨 dipakai | nilai | 2 dari 4 (int) 🔒 |
| 📦 heap | `0x506` | `00000000` | 🟨 dipakai | nilai | 3 dari 4 (int) 🔒 |
| 📦 heap | `0x507` | `00000000` | 🟨 dipakai | nilai | 4 dari 4 (int) 🔒 |

### Langkah 2: `budi.umur = 4;`

| Area&emsp;&emsp; | Address&emsp;&emsp; | Value&emsp;&emsp;&emsp;&emsp; | Status&emsp;&emsp;&emsp; | Milik&emsp;&emsp;&emsp; | Byte ke-&emsp;&emsp; |
|:---|:---|:---|:---|:---|:---|
| 📘 stack | `0x100` | `00000000` | 🟦 dipakai | **budi = address 0x500** | 1 dari 8 (address) |
| 📘 stack | `0x101` | `00000101` | 🟦 dipakai | budi | 2 dari 8 (address) |
| 📘 stack | `0x102` | `00000000` | 🟦 dipakai | budi | 3 dari 8 (address) 🔒 |
| 📘 stack | `0x103` | `00000000` | 🟦 dipakai | budi | 4 dari 8 (address) 🔒 |
| 📘 stack | `0x104` | `00000000` | 🟦 dipakai | budi | 5 dari 8 (address) 🔒 |
| 📘 stack | `0x105` | `00000000` | 🟦 dipakai | budi | 6 dari 8 (address) 🔒 |
| 📘 stack | `0x106` | `00000000` | 🟦 dipakai | budi | 7 dari 8 (address) 🔒 |
| 📘 stack | `0x107` | `00000000` | 🟦 dipakai | budi | 8 dari 8 (address) 🔒 |
| ... | | | | | |
| 📦 heap | `0x500` | `00000100` | 🟥 **berubah** | **umur = 4** | 1 dari 4 (int) |
| 📦 heap | `0x501` | `00000000` | 🟧 dipakai | umur | 2 dari 4 (int) 🔒 |
| 📦 heap | `0x502` | `00000000` | 🟧 dipakai | umur | 3 dari 4 (int) 🔒 |
| 📦 heap | `0x503` | `00000000` | 🟧 dipakai | umur | 4 dari 4 (int) 🔒 |
| 📦 heap | `0x504` | `00000000` | 🟨 dipakai | **nilai = 0** | 1 dari 4 (int) |
| 📦 heap | `0x505` | `00000000` | 🟨 dipakai | nilai | 2 dari 4 (int) 🔒 |
| 📦 heap | `0x506` | `00000000` | 🟨 dipakai | nilai | 3 dari 4 (int) 🔒 |
| 📦 heap | `0x507` | `00000000` | 🟨 dipakai | nilai | 4 dari 4 (int) 🔒 |

### Langkah 3: `budi.nilai = 3;`

| Area&emsp;&emsp; | Address&emsp;&emsp; | Value&emsp;&emsp;&emsp;&emsp; | Status&emsp;&emsp;&emsp; | Milik&emsp;&emsp;&emsp; | Byte ke-&emsp;&emsp; |
|:---|:---|:---|:---|:---|:---|
| 📘 stack | `0x100` | `00000000` | 🟦 dipakai | **budi = address 0x500** | 1 dari 8 (address) |
| 📘 stack | `0x101` | `00000101` | 🟦 dipakai | budi | 2 dari 8 (address) |
| 📘 stack | `0x102` | `00000000` | 🟦 dipakai | budi | 3 dari 8 (address) 🔒 |
| 📘 stack | `0x103` | `00000000` | 🟦 dipakai | budi | 4 dari 8 (address) 🔒 |
| 📘 stack | `0x104` | `00000000` | 🟦 dipakai | budi | 5 dari 8 (address) 🔒 |
| 📘 stack | `0x105` | `00000000` | 🟦 dipakai | budi | 6 dari 8 (address) 🔒 |
| 📘 stack | `0x106` | `00000000` | 🟦 dipakai | budi | 7 dari 8 (address) 🔒 |
| 📘 stack | `0x107` | `00000000` | 🟦 dipakai | budi | 8 dari 8 (address) 🔒 |
| ... | | | | | |
| 📦 heap | `0x500` | `00000100` | 🟧 dipakai | **umur = 4** | 1 dari 4 (int) |
| 📦 heap | `0x501` | `00000000` | 🟧 dipakai | umur | 2 dari 4 (int) 🔒 |
| 📦 heap | `0x502` | `00000000` | 🟧 dipakai | umur | 3 dari 4 (int) 🔒 |
| 📦 heap | `0x503` | `00000000` | 🟧 dipakai | umur | 4 dari 4 (int) 🔒 |
| 📦 heap | `0x504` | `00000011` | 🟥 **berubah** | **nilai = 3** | 1 dari 4 (int) |
| 📦 heap | `0x505` | `00000000` | 🟨 dipakai | nilai | 2 dari 4 (int) 🔒 |
| 📦 heap | `0x506` | `00000000` | 🟨 dipakai | nilai | 3 dari 4 (int) 🔒 |
| 📦 heap | `0x507` | `00000000` | 🟨 dipakai | nilai | 4 dari 4 (int) 🔒 |

Field juga bisa langsung diisi saat object dibuat:

```csharp
Siswa budi = new Siswa { umur = 4, nilai = 3 };
```

## Array dan object

| &emsp;&emsp; | Array&emsp;&emsp;&emsp;&emsp; | Object |
|:---|:---|:---|
| Letak isi | heap | heap |
| Isi variable | address | address |
| Menyebut isinya | `x[0]` | `budi.umur` |
| Tipe isinya | harus sama | boleh berbeda |
| Length | ada | tidak ada |

Object tidak butuh Length, karena jumlah field-nya sudah pasti dari class.

## Yang perlu diingat

- Class = rancangan. Object = wujudnya di heap.
- Variable object berisi address.

## Definisi (untuk interview)

- **Class** adalah blueprint (rancangan) yang mendefinisikan data dan perilaku sebuah object.
  - *English:* A **class** is a blueprint that defines the data and behavior of an object.
- **Object** adalah instance dari sebuah class, yaitu wujud nyatanya di memori saat program berjalan.
  - *English:* An **object** is an instance of a class, which exists in memory while the program runs.

---

[Sebelumnya](09-array-string.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](11-isi-object-di-memori.md)
