# 6.12 Menyalin Object

> **Ibaratnya:** Menyalin address seperti memberi kunci cadangan, bukan membuat kamar baru.

Tanda `=` menyalin isi variable. Isi variable object adalah address, jadi object-nya tetap satu.

```csharp
Siswa s = new Siswa { umur = 4, nilai = 3 };     // Langkah 1
Siswa t = s;                                     // Langkah 2
t.umur = 2;                                      // Langkah 3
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

### Langkah 1: `Siswa s = new Siswa { umur = 4, nilai = 3 };`

| Area&emsp;&emsp; | Address&emsp;&emsp; | Value&emsp;&emsp;&emsp;&emsp; | Status&emsp;&emsp;&emsp; | Milik&emsp;&emsp;&emsp; | Byte ke-&emsp;&emsp; |
|:---|:---|:---|:---|:---|:---|
| 📘 stack | `0x100` | `00000000` | 🟦 dipakai | **s = address 0x500** | 1 dari 8 (address) |
| 📘 stack | `0x101` | `00000101` | 🟦 dipakai | s | 2 dari 8 (address) |
| 📘 stack | `0x102` | `00000000` | 🟦 dipakai | s | 3 dari 8 (address) 🔒 |
| 📘 stack | `0x103` | `00000000` | 🟦 dipakai | s | 4 dari 8 (address) 🔒 |
| 📘 stack | `0x104` | `00000000` | 🟦 dipakai | s | 5 dari 8 (address) 🔒 |
| 📘 stack | `0x105` | `00000000` | 🟦 dipakai | s | 6 dari 8 (address) 🔒 |
| 📘 stack | `0x106` | `00000000` | 🟦 dipakai | s | 7 dari 8 (address) 🔒 |
| 📘 stack | `0x107` | `00000000` | 🟦 dipakai | s | 8 dari 8 (address) 🔒 |
| 📘 stack | `0x108` | `????????` | 🟩 free |  |  |
| 📘 stack | `0x109` | `????????` | 🟩 free |  |  |
| 📘 stack | `0x10A` | `????????` | 🟩 free |  |  |
| 📘 stack | `0x10B` | `????????` | 🟩 free |  |  |
| 📘 stack | `0x10C` | `????????` | 🟩 free |  |  |
| 📘 stack | `0x10D` | `????????` | 🟩 free |  |  |
| 📘 stack | `0x10E` | `????????` | 🟩 free |  |  |
| 📘 stack | `0x10F` | `????????` | 🟩 free |  |  |
| ... | | | | | |
| 📦 heap | `0x500` | `00000100` | 🟧 dipakai | **umur = 4** | 1 dari 4 (int) |
| 📦 heap | `0x501` | `00000000` | 🟧 dipakai | umur | 2 dari 4 (int) 🔒 |
| 📦 heap | `0x502` | `00000000` | 🟧 dipakai | umur | 3 dari 4 (int) 🔒 |
| 📦 heap | `0x503` | `00000000` | 🟧 dipakai | umur | 4 dari 4 (int) 🔒 |
| 📦 heap | `0x504` | `00000011` | 🟪 dipakai | **nilai = 3** | 1 dari 4 (int) |
| 📦 heap | `0x505` | `00000000` | 🟪 dipakai | nilai | 2 dari 4 (int) 🔒 |
| 📦 heap | `0x506` | `00000000` | 🟪 dipakai | nilai | 3 dari 4 (int) 🔒 |
| 📦 heap | `0x507` | `00000000` | 🟪 dipakai | nilai | 4 dari 4 (int) 🔒 |

### Langkah 2: `Siswa t = s;`

| Area&emsp;&emsp; | Address&emsp;&emsp; | Value&emsp;&emsp;&emsp;&emsp; | Status&emsp;&emsp;&emsp; | Milik&emsp;&emsp;&emsp; | Byte ke-&emsp;&emsp; |
|:---|:---|:---|:---|:---|:---|
| 📘 stack | `0x100` | `00000000` | 🟦 dipakai | **s = address 0x500** | 1 dari 8 (address) |
| 📘 stack | `0x101` | `00000101` | 🟦 dipakai | s | 2 dari 8 (address) |
| 📘 stack | `0x102` | `00000000` | 🟦 dipakai | s | 3 dari 8 (address) 🔒 |
| 📘 stack | `0x103` | `00000000` | 🟦 dipakai | s | 4 dari 8 (address) 🔒 |
| 📘 stack | `0x104` | `00000000` | 🟦 dipakai | s | 5 dari 8 (address) 🔒 |
| 📘 stack | `0x105` | `00000000` | 🟦 dipakai | s | 6 dari 8 (address) 🔒 |
| 📘 stack | `0x106` | `00000000` | 🟦 dipakai | s | 7 dari 8 (address) 🔒 |
| 📘 stack | `0x107` | `00000000` | 🟦 dipakai | s | 8 dari 8 (address) 🔒 |
| 📘 stack | `0x108` | `00000000` | 🟨 dipakai | **t = address 0x500** | 1 dari 8 (address) |
| 📘 stack | `0x109` | `00000101` | 🟨 dipakai | t | 2 dari 8 (address) |
| 📘 stack | `0x10A` | `00000000` | 🟨 dipakai | t | 3 dari 8 (address) 🔒 |
| 📘 stack | `0x10B` | `00000000` | 🟨 dipakai | t | 4 dari 8 (address) 🔒 |
| 📘 stack | `0x10C` | `00000000` | 🟨 dipakai | t | 5 dari 8 (address) 🔒 |
| 📘 stack | `0x10D` | `00000000` | 🟨 dipakai | t | 6 dari 8 (address) 🔒 |
| 📘 stack | `0x10E` | `00000000` | 🟨 dipakai | t | 7 dari 8 (address) 🔒 |
| 📘 stack | `0x10F` | `00000000` | 🟨 dipakai | t | 8 dari 8 (address) 🔒 |
| ... | | | | | |
| 📦 heap | `0x500` | `00000100` | 🟧 dipakai | **umur = 4** | 1 dari 4 (int) |
| 📦 heap | `0x501` | `00000000` | 🟧 dipakai | umur | 2 dari 4 (int) 🔒 |
| 📦 heap | `0x502` | `00000000` | 🟧 dipakai | umur | 3 dari 4 (int) 🔒 |
| 📦 heap | `0x503` | `00000000` | 🟧 dipakai | umur | 4 dari 4 (int) 🔒 |
| 📦 heap | `0x504` | `00000011` | 🟪 dipakai | **nilai = 3** | 1 dari 4 (int) |
| 📦 heap | `0x505` | `00000000` | 🟪 dipakai | nilai | 2 dari 4 (int) 🔒 |
| 📦 heap | `0x506` | `00000000` | 🟪 dipakai | nilai | 3 dari 4 (int) 🔒 |
| 📦 heap | `0x507` | `00000000` | 🟪 dipakai | nilai | 4 dari 4 (int) 🔒 |

### Langkah 3: `t.umur = 2;`

| Area&emsp;&emsp; | Address&emsp;&emsp; | Value&emsp;&emsp;&emsp;&emsp; | Status&emsp;&emsp;&emsp; | Milik&emsp;&emsp;&emsp; | Byte ke-&emsp;&emsp; |
|:---|:---|:---|:---|:---|:---|
| 📘 stack | `0x100` | `00000000` | 🟦 dipakai | **s = address 0x500** | 1 dari 8 (address) |
| 📘 stack | `0x101` | `00000101` | 🟦 dipakai | s | 2 dari 8 (address) |
| 📘 stack | `0x102` | `00000000` | 🟦 dipakai | s | 3 dari 8 (address) 🔒 |
| 📘 stack | `0x103` | `00000000` | 🟦 dipakai | s | 4 dari 8 (address) 🔒 |
| 📘 stack | `0x104` | `00000000` | 🟦 dipakai | s | 5 dari 8 (address) 🔒 |
| 📘 stack | `0x105` | `00000000` | 🟦 dipakai | s | 6 dari 8 (address) 🔒 |
| 📘 stack | `0x106` | `00000000` | 🟦 dipakai | s | 7 dari 8 (address) 🔒 |
| 📘 stack | `0x107` | `00000000` | 🟦 dipakai | s | 8 dari 8 (address) 🔒 |
| 📘 stack | `0x108` | `00000000` | 🟨 dipakai | **t = address 0x500** | 1 dari 8 (address) |
| 📘 stack | `0x109` | `00000101` | 🟨 dipakai | t | 2 dari 8 (address) |
| 📘 stack | `0x10A` | `00000000` | 🟨 dipakai | t | 3 dari 8 (address) 🔒 |
| 📘 stack | `0x10B` | `00000000` | 🟨 dipakai | t | 4 dari 8 (address) 🔒 |
| 📘 stack | `0x10C` | `00000000` | 🟨 dipakai | t | 5 dari 8 (address) 🔒 |
| 📘 stack | `0x10D` | `00000000` | 🟨 dipakai | t | 6 dari 8 (address) 🔒 |
| 📘 stack | `0x10E` | `00000000` | 🟨 dipakai | t | 7 dari 8 (address) 🔒 |
| 📘 stack | `0x10F` | `00000000` | 🟨 dipakai | t | 8 dari 8 (address) 🔒 |
| ... | | | | | |
| 📦 heap | `0x500` | `00000010` | 🟥 **berubah** | **umur = 2** | 1 dari 4 (int) |
| 📦 heap | `0x501` | `00000000` | 🟧 dipakai | umur | 2 dari 4 (int) 🔒 |
| 📦 heap | `0x502` | `00000000` | 🟧 dipakai | umur | 3 dari 4 (int) 🔒 |
| 📦 heap | `0x503` | `00000000` | 🟧 dipakai | umur | 4 dari 4 (int) 🔒 |
| 📦 heap | `0x504` | `00000011` | 🟪 dipakai | **nilai = 3** | 1 dari 4 (int) |
| 📦 heap | `0x505` | `00000000` | 🟪 dipakai | nilai | 2 dari 4 (int) 🔒 |
| 📦 heap | `0x506` | `00000000` | 🟪 dipakai | nilai | 3 dari 4 (int) 🔒 |
| 📦 heap | `0x507` | `00000000` | 🟪 dipakai | nilai | 4 dari 4 (int) 🔒 |

`s.umur` sekarang juga 2, karena `s` dan `t` menunjuk ke object yang sama.

## Kalau ingin dua object

Pakai `new` dua kali. **Hitung kata `new`:** satu `new` berarti satu object.

## Field string di object yang dipakai bersama

Kalau `Siswa` punya field `nama`, maka `t.nama = "AC";` membuat `s.nama` juga "AC". Yang berubah adalah address di dalam object. Tulisan lamanya sendiri tidak disentuh.

## Yang bisa diubah dan yang tidak

| Reference type&emsp;&emsp; | Isinya di heap bisa diubah? |
|:---|:---|
| Array | ya |
| Object dari class | ya |
| `string` | tidak (immutable) |

## Yang perlu diingat

- Menyalin variable object = menyalin address.
- Perubahan lewat satu variable terlihat dari variable lain yang menunjuk ke object yang sama.

## Definisi (untuk interview)

- **Shallow copy** adalah salinan object baru yang field reference-nya masih menunjuk ke object yang sama dengan aslinya.
  - *English:* A **shallow copy** is a new object whose reference fields still point to the same objects as the original.
- **Deep copy** adalah salinan yang ikut menyalin semua object di dalamnya, sehingga keduanya benar-benar terpisah. Keduanya berbeda dari `b = a`, yang hanya menyalin reference.
  - *English:* A **deep copy** also copies all the objects inside it, so the two are fully independent. Both differ from `b = a`, which copies only the reference.

---

[Sebelumnya](11-isi-object-di-memori.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](13-null.md)
