# 6.11 Isi Object di Memori

> **Ibaratnya:** Seperti koper dengan sekat. Setiap barang punya tempat sendiri, kadang ada celah kosong di antaranya.

🔒 = isinya 0, tetapi address itu sudah di-allocate karena tipe datanya. `????????` = garbage value.

## Field dengan tipe berbeda

```csharp
class Data
{
    public char huruf;     // 2 byte
    public int angka;      // 4 byte
    public byte kecil;     // 1 byte
}

Data d = new Data { huruf = 'A', angka = 3, kecil = 2 };     // Langkah 1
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

### Langkah 1: object dibuat dan diisi

| Area&emsp;&emsp; | Address&emsp;&emsp; | Value&emsp;&emsp;&emsp;&emsp; | Status&emsp;&emsp;&emsp; | Milik&emsp;&emsp;&emsp; | Byte ke-&emsp;&emsp; |
|:---|:---|:---|:---|:---|:---|
| 📘 stack | `0x100` | `00000000` | 🟦 dipakai | **d = address 0x500** | 1 dari 8 (address) |
| 📘 stack | `0x101` | `00000101` | 🟦 dipakai | d | 2 dari 8 (address) |
| 📘 stack | `0x102` | `00000000` | 🟦 dipakai | d | 3 dari 8 (address) 🔒 |
| 📘 stack | `0x103` | `00000000` | 🟦 dipakai | d | 4 dari 8 (address) 🔒 |
| 📘 stack | `0x104` | `00000000` | 🟦 dipakai | d | 5 dari 8 (address) 🔒 |
| 📘 stack | `0x105` | `00000000` | 🟦 dipakai | d | 6 dari 8 (address) 🔒 |
| 📘 stack | `0x106` | `00000000` | 🟦 dipakai | d | 7 dari 8 (address) 🔒 |
| 📘 stack | `0x107` | `00000000` | 🟦 dipakai | d | 8 dari 8 (address) 🔒 |
| ... | | | | | |
| 📦 heap | `0x500` | `00000011` | 🟧 dipakai | **angka = 3** | 1 dari 4 (int) |
| 📦 heap | `0x501` | `00000000` | 🟧 dipakai | angka | 2 dari 4 (int) 🔒 |
| 📦 heap | `0x502` | `00000000` | 🟧 dipakai | angka | 3 dari 4 (int) 🔒 |
| 📦 heap | `0x503` | `00000000` | 🟧 dipakai | angka | 4 dari 4 (int) 🔒 |
| 📦 heap | `0x504` | `01000001` | 🟨 dipakai | **huruf = 'A' (65)** | 1 dari 2 (char) |
| 📦 heap | `0x505` | `00000000` | 🟨 dipakai | huruf | 2 dari 2 (char) 🔒 |
| 📦 heap | `0x506` | `00000010` | 🟪 dipakai | **kecil = 2** | 1 dari 1 (byte) |
| 📦 heap | `0x507` | `00000000` | ⬛ padding |  |  |

Urutannya berbeda dari yang kita tulis. Untuk class, C# boleh mengaturnya, biasanya dari yang terbesar ke yang terkecil.

## Padding

CPU 64-bit mengambil data per kotak 8 byte. Kalau sebuah data terpotong di dua kotak, CPU harus mengambil dua kali. Supaya itu tidak terjadi, ukuran object **dibulatkan ke kelipatan 8**. Byte kosongnya disebut **padding**.

| Total field&emsp;&emsp; | Dibulatkan&emsp;&emsp; | Padding |
|:---|:---|:---|
| 7 byte | 8 | 1 byte |
| 8 byte | 8 | 0 |
| 12 byte | 16 | 4 byte |

C# mengaturnya sendiri. Array dan string juga dibulatkan, tetapi tidak ditulis di catatan ini.

---

## Field bertipe string

```csharp
class Siswa
{
    public string nama;     // address, 8 byte
    public int umur;        // value, 4 byte
}

Siswa s = new Siswa { nama = "AB", umur = 4 };     // Langkah 1
```

```
STACK              HEAP (object Siswa)          HEAP (string)
s [ 0x500 ] ---->  nama [ 0x510 ] ----------->  0x510: "AB"
                   umur [ 4 ]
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

### Langkah 1: object dibuat dan diisi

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
| ... | | | | | |
| 📦 heap | `0x500` | `00010000` | 🟧 dipakai | **nama = address 0x510** | 1 dari 8 (address) |
| 📦 heap | `0x501` | `00000101` | 🟧 dipakai | nama | 2 dari 8 (address) |
| 📦 heap | `0x502` | `00000000` | 🟧 dipakai | nama | 3 dari 8 (address) 🔒 |
| 📦 heap | `0x503` | `00000000` | 🟧 dipakai | nama | 4 dari 8 (address) 🔒 |
| 📦 heap | `0x504` | `00000000` | 🟧 dipakai | nama | 5 dari 8 (address) 🔒 |
| 📦 heap | `0x505` | `00000000` | 🟧 dipakai | nama | 6 dari 8 (address) 🔒 |
| 📦 heap | `0x506` | `00000000` | 🟧 dipakai | nama | 7 dari 8 (address) 🔒 |
| 📦 heap | `0x507` | `00000000` | 🟧 dipakai | nama | 8 dari 8 (address) 🔒 |
| 📦 heap | `0x508` | `00000100` | 🟨 dipakai | **umur = 4** | 1 dari 4 (int) |
| 📦 heap | `0x509` | `00000000` | 🟨 dipakai | umur | 2 dari 4 (int) 🔒 |
| 📦 heap | `0x50A` | `00000000` | 🟨 dipakai | umur | 3 dari 4 (int) 🔒 |
| 📦 heap | `0x50B` | `00000000` | 🟨 dipakai | umur | 4 dari 4 (int) 🔒 |
| 📦 heap | `0x50C` | `00000000` | ⬛ padding |  |  |
| 📦 heap | `0x50D` | `00000000` | ⬛ padding |  |  |
| 📦 heap | `0x50E` | `00000000` | ⬛ padding |  |  |
| 📦 heap | `0x50F` | `00000000` | ⬛ padding |  |  |
| 📦 heap | `0x510` | `00000010` | 🟪 dipakai | **Length "AB" = 2** | 1 dari 4 (int) |
| 📦 heap | `0x511` | `00000000` | 🟪 dipakai | Length "AB" | 2 dari 4 (int) 🔒 |
| 📦 heap | `0x512` | `00000000` | 🟪 dipakai | Length "AB" | 3 dari 4 (int) 🔒 |
| 📦 heap | `0x513` | `00000000` | 🟪 dipakai | Length "AB" | 4 dari 4 (int) 🔒 |
| 📦 heap | `0x514` | `01000001` | 🟫 dipakai | **'A' (65)** | 1 dari 2 (char) |
| 📦 heap | `0x515` | `00000000` | 🟫 dipakai | 'A' | 2 dari 2 (char) 🔒 |
| 📦 heap | `0x516` | `01000010` | 🟫 dipakai | **'B' (66)** | 1 dari 2 (char) |
| 📦 heap | `0x517` | `00000000` | 🟫 dipakai | 'B' | 2 dari 2 (char) 🔒 |

## Yang perlu diingat

- Field value type berisi value. Field reference type berisi address.
- Padding = byte kosong supaya CPU lebih cepat.

## Definisi (untuk interview)

- **Field** adalah variable yang dideklarasikan di dalam class atau struct dan menyimpan data milik object.
  - *English:* A **field** is a variable declared in a class or struct that stores an object's data.
- **Padding** adalah byte kosong yang disisipkan supaya setiap data berada di address yang sesuai dengan alignment-nya.
  - *English:* **Padding** is unused bytes inserted so that each piece of data is placed at an address that matches its alignment.

---

[Sebelumnya](10-class-dan-object.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](12-menyalin-object.md)
