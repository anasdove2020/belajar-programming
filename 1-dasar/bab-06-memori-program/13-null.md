# 6.13 Null

> **Ibaratnya:** Seperti kertas alamat yang kosong. Kertasnya ada, tetapi tidak menunjuk ke mana pun.

`null` artinya variable reference yang **tidak menunjuk ke mana pun**.

```csharp
int[] x = null;            // Langkah 1
x = new int[] { 1 };       // Langkah 2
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
| ... | | | | | |
| 📦 heap | `0x500` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x501` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x502` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x503` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x504` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x505` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x506` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x507` | `????????` | 🟩 free |  |  |

### Langkah 1: `int[] x = null;`

`x` sudah punya tempat di stack, tetapi isinya address 0. Di heap belum ada apa-apa.

| Area&emsp;&emsp; | Address&emsp;&emsp; | Value&emsp;&emsp;&emsp;&emsp; | Status&emsp;&emsp; | Milik&emsp;&emsp; | Byte ke-&emsp;&emsp; |
|:---|:---|:---|:---|:---|:---|
| 📘 stack | `0x100` | `00000000` | 🟦 dipakai | **x = null (address 0)** | 1 dari 8 (address) |
| 📘 stack | `0x101` | `00000000` | 🟦 dipakai | x | 2 dari 8 (address) 🔒 |
| 📘 stack | `0x102` | `00000000` | 🟦 dipakai | x | 3 dari 8 (address) 🔒 |
| 📘 stack | `0x103` | `00000000` | 🟦 dipakai | x | 4 dari 8 (address) 🔒 |
| 📘 stack | `0x104` | `00000000` | 🟦 dipakai | x | 5 dari 8 (address) 🔒 |
| 📘 stack | `0x105` | `00000000` | 🟦 dipakai | x | 6 dari 8 (address) 🔒 |
| 📘 stack | `0x106` | `00000000` | 🟦 dipakai | x | 7 dari 8 (address) 🔒 |
| 📘 stack | `0x107` | `00000000` | 🟦 dipakai | x | 8 dari 8 (address) 🔒 |
| ... | | | | | |
| 📦 heap | `0x500` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x501` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x502` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x503` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x504` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x505` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x506` | `????????` | 🟩 free |  |  |
| 📦 heap | `0x507` | `????????` | 🟩 free |  |  |

### Langkah 2: `x = new int[] { 1 };`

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
| ... | | | | | |
| 📦 heap | `0x500` | `00000001` | 🟪 dipakai | **Length = 1** | 1 dari 4 (int) |
| 📦 heap | `0x501` | `00000000` | 🟪 dipakai | Length | 2 dari 4 (int) 🔒 |
| 📦 heap | `0x502` | `00000000` | 🟪 dipakai | Length | 3 dari 4 (int) 🔒 |
| 📦 heap | `0x503` | `00000000` | 🟪 dipakai | Length | 4 dari 4 (int) 🔒 |
| 📦 heap | `0x504` | `00000001` | 🟧 dipakai | **x[0] = 1** | 1 dari 4 (int) |
| 📦 heap | `0x505` | `00000000` | 🟧 dipakai | x[0] | 2 dari 4 (int) 🔒 |
| 📦 heap | `0x506` | `00000000` | 🟧 dipakai | x[0] | 3 dari 4 (int) 🔒 |
| 📦 heap | `0x507` | `00000000` | 🟧 dipakai | x[0] | 4 dari 4 (int) 🔒 |

## Apa yang terjadi kalau null dipakai?

```csharp
int[] x = null;
Console.WriteLine(x[0]);     // error saat jalan
```

Tidak ada array yang bisa dibuka, jadi program berhenti dengan error **NullReferenceException**. Ini salah satu error yang paling sering ditemui.

## Cara menghindarinya

Periksa dulu sebelum dipakai:

```csharp
string? nama = null;

if (nama != null)
{
    Console.WriteLine(nama.Length);
}
else
{
    Console.WriteLine("nama belum diisi");
}
```

## Jangan tertukar

| Kode&emsp;&emsp; | Artinya |
|:---|:---|
| `string s = null;` | tidak ada string sama sekali |
| `string s = "";` | ada string, tetapi panjangnya 0 |

## Yang perlu diingat

- `null` = tidak menunjuk ke mana pun.
- Hanya untuk reference type. `int` biasa tidak bisa `null`.
- Memakai isi dari `null` menyebabkan error.

## Definisi (untuk interview)

- **null** adalah nilai yang menyatakan bahwa sebuah reference tidak menunjuk ke object mana pun.
  - *English:* **null** is a value that indicates that a reference does not point to any object.
- **NullReferenceException** adalah error saat program mencoba mengakses anggota dari reference yang bernilai `null`.
  - *English:* A **NullReferenceException** is an error thrown when a program tries to access a member through a `null` reference.

---

[Sebelumnya](12-menyalin-object.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](14-method-dan-memori.md)
