# 6.8 Kenapa Isi String Tidak Bisa Diubah?

> **Ibaratnya:** Seperti tulisan yang sudah dicetak di buku. Mau mengubahnya? Cetak yang baru.

```csharp
string kata = "AB";
kata[1] = 'C';       // error
kata = "AC";         // boleh
```

Tulisan yang sudah ada di heap **tidak pernah berubah**. Yang bisa berganti adalah address di variable. Sifat ini disebut **immutable**.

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

### Langkah 1: `string kata = "AB";`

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
| 📦 heap | `0x504` | `01000001` | 🟧 dipakai | **kata[0] = 'A'** | 1 dari 2 (char) |
| 📦 heap | `0x505` | `00000000` | 🟧 dipakai | kata[0] | 2 dari 2 (char) 🔒 |
| 📦 heap | `0x506` | `01000010` | 🟧 dipakai | **kata[1] = 'B'** | 1 dari 2 (char) |
| 📦 heap | `0x507` | `00000000` | 🟧 dipakai | kata[1] | 2 dari 2 (char) 🔒 |
| 📦 heap | `0x508` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x509` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x50A` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x50B` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x50C` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x50D` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x50E` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x50F` | `????????` | 🟩 free |  |  |

### Langkah 2: `kata = "AC";`

"AC" ada di address lain. Isi `kata` diganti, sedangkan "AB" tidak disentuh.

| Area&emsp;&emsp; | Address&emsp;&emsp; | Value&emsp;&emsp;&emsp;&emsp; | Status&emsp;&emsp;&emsp; | Milik&emsp;&emsp;&emsp; | Byte ke-&emsp;&emsp; |
|:---|:---|:---|:---|:---|:---|
| 📘 stack | `0x100` | `00001000` | 🟥 **berubah** | **kata = address 0x508** | 1 dari 8 (address) |
| 📘 stack | `0x101` | `00000101` | 🟦 dipakai | kata | 2 dari 8 (address) |
| 📘 stack | `0x102` | `00000000` | 🟦 dipakai | kata | 3 dari 8 (address) 🔒 |
| 📘 stack | `0x103` | `00000000` | 🟦 dipakai | kata | 4 dari 8 (address) 🔒 |
| 📘 stack | `0x104` | `00000000` | 🟦 dipakai | kata | 5 dari 8 (address) 🔒 |
| 📘 stack | `0x105` | `00000000` | 🟦 dipakai | kata | 6 dari 8 (address) 🔒 |
| 📘 stack | `0x106` | `00000000` | 🟦 dipakai | kata | 7 dari 8 (address) 🔒 |
| 📘 stack | `0x107` | `00000000` | 🟦 dipakai | kata | 8 dari 8 (address) 🔒 |
| ... | | | | | |
| 📦 heap | `0x500` | `00000010` | ⬜ string lama | **Length = 2** | 1 dari 4 (int) |
| 📦 heap | `0x501` | `00000000` | ⬜ string lama | Length | 2 dari 4 (int) 🔒 |
| 📦 heap | `0x502` | `00000000` | ⬜ string lama | Length | 3 dari 4 (int) 🔒 |
| 📦 heap | `0x503` | `00000000` | ⬜ string lama | Length | 4 dari 4 (int) 🔒 |
| 📦 heap | `0x504` | `01000001` | ⬜ string lama | **[0] = 'A'** | 1 dari 2 (char) |
| 📦 heap | `0x505` | `00000000` | ⬜ string lama | [0] | 2 dari 2 (char) 🔒 |
| 📦 heap | `0x506` | `01000010` | ⬜ string lama | **[1] = 'B'** | 1 dari 2 (char) |
| 📦 heap | `0x507` | `00000000` | ⬜ string lama | [1] | 2 dari 2 (char) 🔒 |
| 📦 heap | `0x508` | `00000010` | 🟪 dipakai | **Length = 2** | 1 dari 4 (int) |
| 📦 heap | `0x509` | `00000000` | 🟪 dipakai | Length | 2 dari 4 (int) 🔒 |
| 📦 heap | `0x50A` | `00000000` | 🟪 dipakai | Length | 3 dari 4 (int) 🔒 |
| 📦 heap | `0x50B` | `00000000` | 🟪 dipakai | Length | 4 dari 4 (int) 🔒 |
| 📦 heap | `0x50C` | `01000001` | 🟧 dipakai | **kata[0] = 'A'** | 1 dari 2 (char) |
| 📦 heap | `0x50D` | `00000000` | 🟧 dipakai | kata[0] | 2 dari 2 (char) 🔒 |
| 📦 heap | `0x50E` | `01000011` | 🟧 dipakai | **kata[1] = 'C'** | 1 dari 2 (char) |
| 📦 heap | `0x50F` | `00000000` | 🟧 dipakai | kata[1] | 2 dari 2 (char) 🔒 |

## Apa gunanya dikunci?

Supaya aman saat dua variable menunjuk ke tulisan yang sama:

```csharp
string a = "AB";
string b = a;
b = "AC";          // a tetap "AB"
```

```
a [ 0x500 ] ------->  0x500: "AB"     <- tidak disentuh
b [ 0x508 ] ------->  0x508: "AC"
```

Kalau isinya boleh diubah, `a` ikut berubah tanpa kita sadari.

## Kenapa array boleh diubah?

| &emsp;&emsp; | String&emsp;&emsp;&emsp;&emsp; | Array |
|:---|:---|:---|
| Dianggap sebagai | satu nilai utuh, seperti angka | wadah berisi banyak value |
| Ukuran biasanya | pendek | bisa sangat besar |
| Pilihan C# | dikunci, supaya aman | boleh diubah, supaya hemat |

Ini keputusan pembuat C#, bukan keterbatasan RAM. Kalau perlu mengubah tulisan berkali-kali, ada tipe khusus bernama `StringBuilder`.

## Yang perlu diingat

- Isi string di heap tidak bisa diubah.
- Variable string boleh menunjuk ke string lain.
- Dalam pemakaian, string berperilaku seperti `int`.

## Definisi (untuk interview)

- **Immutable** adalah sifat object yang isinya tidak bisa diubah setelah dibuat. String di C# immutable, sehingga setiap operasi yang "mengubah" string sebenarnya menghasilkan string baru.
  - *English:* **Immutable** means that an object cannot be changed after it is created. Strings in C# are immutable, so any operation that appears to modify a string actually produces a new one.

---

[Sebelumnya](07-char-dan-string-di-memori.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](09-array-string.md)
