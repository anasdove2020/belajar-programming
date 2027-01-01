# 6.7 Char dan String di Memori

> **Ibaratnya:** Satu huruf muat di saku. Satu kalimat harus ditaruh di gudang, dan yang dibawa hanya alamatnya.

Dasarnya ada di [Char](../bab-05-tipe-data/09-char.md) dan [String](../bab-05-tipe-data/10-string.md). Di sini kita lihat letaknya di stack dan heap.

🔒 = isinya 0, tetapi address itu sudah di-allocate karena tipe datanya. `????????` = garbage value.

## Char: value type

Value-nya langsung ada di variable. Yang disimpan adalah nomor karakternya, 2 byte.

```csharp
char huruf = 'A';      // Langkah 1
char angka = '1';      // Langkah 2
```

### Langkah 0: belum ada variable

| Area&emsp;&emsp; | Address&emsp;&emsp; | Value&emsp;&emsp;&emsp;&emsp; | Status&emsp;&emsp;&emsp; | Milik&emsp;&emsp;&emsp; | Byte ke-&emsp;&emsp; |
|:---|:---|:---|:---|:---|:---|
| 📘 stack | `0x100` | `????????` | 🟩 free |  |  |
| 📘 stack | `0x101` | `????????` | 🟩 free |  |  |
| 📘 stack | `0x102` | `????????` | 🟩 free |  |  |
| 📘 stack | `0x103` | `????????` | 🟩 free |  |  |

### Langkah 1: `char huruf = 'A';`

A = 65

| Area&emsp;&emsp; | Address&emsp;&emsp; | Value&emsp;&emsp;&emsp;&emsp; | Status&emsp;&emsp;&emsp; | Milik&emsp;&emsp;&emsp; | Byte ke-&emsp;&emsp; |
|:---|:---|:---|:---|:---|:---|
| 📘 stack | `0x100` | `01000001` | 🟦 dipakai | **huruf = 'A' (65)** | 1 dari 2 (char) |
| 📘 stack | `0x101` | `00000000` | 🟦 dipakai | huruf | 2 dari 2 (char) 🔒 |
| 📘 stack | `0x102` | `????????` | 🟩 free |  |  |
| 📘 stack | `0x103` | `????????` | 🟩 free |  |  |

### Langkah 2: `char angka = '1';`

Ini karakter 1, bukan angka 1. Nomornya 49.

| Area&emsp;&emsp; | Address&emsp;&emsp; | Value&emsp;&emsp;&emsp;&emsp; | Status&emsp;&emsp;&emsp; | Milik&emsp;&emsp;&emsp; | Byte ke-&emsp;&emsp; |
|:---|:---|:---|:---|:---|:---|
| 📘 stack | `0x100` | `01000001` | 🟦 dipakai | **huruf = 'A' (65)** | 1 dari 2 (char) |
| 📘 stack | `0x101` | `00000000` | 🟦 dipakai | huruf | 2 dari 2 (char) 🔒 |
| 📘 stack | `0x102` | `00110001` | 🟨 dipakai | **angka = '1' (49)** | 1 dari 2 (char) |
| 📘 stack | `0x103` | `00000000` | 🟨 dipakai | angka | 2 dari 2 (char) 🔒 |

Heap tidak dipakai sama sekali.

---

## String: reference type

Variable berisi address. Di heap ada Length, lalu deretan `char`, sama seperti array.

```csharp
string kata = "AB";      // Langkah 1
```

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

### Langkah 1: `string kata = "AB";`

- Heap: 4 (Length) + 2 x 2 = 8 byte
- Stack: `kata`, 8 byte, isinya address

| Area&emsp;&emsp; | Address&emsp;&emsp; | Value&emsp;&emsp;&emsp;&emsp; | Status&emsp;&emsp;&emsp; | Milik&emsp;&emsp;&emsp; | Byte ke-&emsp;&emsp; |
|:---|:---|:---|:---|:---|:---|
| 📘 stack | `0x100` | `00000000` | 🟦 dipakai | **kata = address 0x500** | 1 dari 8 (address) |
| 📘 stack | `0x101` | `00000101` | 🟦 dipakai | kata | 2 dari 8 (address) |
| 📘 stack | `0x102` | `00000000` | 🟦 dipakai | kata | 3 dari 8 (address) 🔒 |
| 📘 stack | `0x103` | `00000000` | 🟦 dipakai | kata | 4 dari 8 (address) 🔒 |
| 📘 stack | `0x104` | `00000000` | 🟦 dipakai | kata | 5 dari 8 (address) 🔒 |
| 📘 stack | `0x105` | `00000000` | 🟦 dipakai | kata | 6 dari 8 (address) 🔒 |
| 📘 stack | `0x106` | `00000000` | 🟦 dipakai | kata | 7 dari 8 (address) 🔒 |
| 📘 stack | `0x107` | `00000000` | 🟦 dipakai | kata | 8 dari 8 (address) 🔒 |
| ... | | | | | |
| 📦 heap | `0x500` | `00000010` | 🟪 dipakai | **Length = 2** | 1 dari 4 (int) |
| 📦 heap | `0x501` | `00000000` | 🟪 dipakai | Length | 2 dari 4 (int) 🔒 |
| 📦 heap | `0x502` | `00000000` | 🟪 dipakai | Length | 3 dari 4 (int) 🔒 |
| 📦 heap | `0x503` | `00000000` | 🟪 dipakai | Length | 4 dari 4 (int) 🔒 |
| 📦 heap | `0x504` | `01000001` | 🟧 dipakai | **kata[0] = 'A' (65)** | 1 dari 2 (char) |
| 📦 heap | `0x505` | `00000000` | 🟧 dipakai | kata[0] | 2 dari 2 (char) 🔒 |
| 📦 heap | `0x506` | `01000010` | 🟧 dipakai | **kata[1] = 'B' (66)** | 1 dari 2 (char) |
| 📦 heap | `0x507` | `00000000` | 🟧 dipakai | kata[1] | 2 dari 2 (char) 🔒 |

## `kata` dan `kata[0]`

| Ditulis&emsp;&emsp; | Tipe&emsp;&emsp; | Isinya |
|:---|:---|:---|
| `kata` | `string` | seluruh tulisan |
| `kata[0]` | `char` | satu karakter |

Contoh ini disederhanakan. C# yang asli juga menyimpan penanda tipe di depan, dan satu karakter nomor 0 di akhir string.

## Yang perlu diingat

- `char` = value type, langsung di variable.
- `string` = reference type, isinya di heap.

## Definisi (untuk interview)

- **char** adalah value type, jadi variable-nya langsung berisi karakternya.
  - *English:* **char** is a value type, so its variable directly contains the character.
- **string** adalah reference type, jadi variable-nya berisi reference ke object teks di heap.
  - *English:* **string** is a reference type, so its variable contains a reference to a text object on the heap.

---

[Sebelumnya](06-garbage-collector.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](08-string-immutable.md)
