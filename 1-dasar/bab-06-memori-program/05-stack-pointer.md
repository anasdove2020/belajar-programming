# 6.5 Stack Pointer

> **Ibaratnya:** Seperti penanda yang menunjuk tempat kosong pertama di rak.

**Stack pointer** adalah register di CPU yang mencatat **satu angka**: address free yang pertama di stack.

- Address sebelum stack pointer: dipakai.
- Address mulai dari stack pointer: free.

👈 = address yang dicatat stack pointer

## Contoh

```csharp
int a = 1;       // Langkah 1
Hitung();        // Langkah 2 dan 3

void Hitung()
{
    int b = 2;
}
```

🔒 = isinya 0, tetapi address itu sudah di-allocate karena tipe datanya. `????????` = garbage value.

### Langkah 0: belum ada variable

Stack pointer = `0x100`

| Area&emsp;&emsp; | Address&emsp;&emsp; | Value&emsp;&emsp;&emsp;&emsp; | Status&emsp;&emsp;&emsp; | Milik&emsp;&emsp;&emsp; | Byte ke-&emsp;&emsp; |
|:---|:---|:---|:---|:---|:---|
| 📘 stack | `0x100` | `????????` | 🟩 free 👈 |  |  |
| 📘 stack | `0x101` | `????????` | 🟩 free |  |  |
| 📘 stack | `0x102` | `????????` | 🟩 free |  |  |
| 📘 stack | `0x103` | `????????` | 🟩 free |  |  |
| 📘 stack | `0x104` | `????????` | 🟩 free |  |  |
| 📘 stack | `0x105` | `????????` | 🟩 free |  |  |
| 📘 stack | `0x106` | `????????` | 🟩 free |  |  |
| 📘 stack | `0x107` | `????????` | 🟩 free |  |  |
| 📘 stack | `0x108` | `????????` | 🟩 free |  |  |

### Langkah 1: `int a = 1;`

Maju 4 byte: `0x100` + 4 = `0x104`

| Area&emsp;&emsp; | Address&emsp;&emsp; | Value&emsp;&emsp;&emsp;&emsp; | Status&emsp;&emsp;&emsp; | Milik&emsp;&emsp;&emsp; | Byte ke-&emsp;&emsp; |
|:---|:---|:---|:---|:---|:---|
| 📘 stack | `0x100` | `00000001` | 🟨 dipakai | **a = 1** | 1 dari 4 (int) |
| 📘 stack | `0x101` | `00000000` | 🟨 dipakai | a | 2 dari 4 (int) 🔒 |
| 📘 stack | `0x102` | `00000000` | 🟨 dipakai | a | 3 dari 4 (int) 🔒 |
| 📘 stack | `0x103` | `00000000` | 🟨 dipakai | a | 4 dari 4 (int) 🔒 |
| 📘 stack | `0x104` | `????????` | 🟩 free 👈 |  |  |
| 📘 stack | `0x105` | `????????` | 🟩 free |  |  |
| 📘 stack | `0x106` | `????????` | 🟩 free |  |  |
| 📘 stack | `0x107` | `????????` | 🟩 free |  |  |
| 📘 stack | `0x108` | `????????` | 🟩 free |  |  |

### Langkah 2: `Hitung` berjalan

Maju 4 byte: `0x104` + 4 = `0x108`

| Area&emsp;&emsp; | Address&emsp;&emsp; | Value&emsp;&emsp;&emsp;&emsp; | Status&emsp;&emsp;&emsp; | Milik&emsp;&emsp;&emsp; | Byte ke-&emsp;&emsp; |
|:---|:---|:---|:---|:---|:---|
| 📘 stack | `0x100` | `00000001` | 🟨 dipakai | **a = 1** | 1 dari 4 (int) |
| 📘 stack | `0x101` | `00000000` | 🟨 dipakai | a | 2 dari 4 (int) 🔒 |
| 📘 stack | `0x102` | `00000000` | 🟨 dipakai | a | 3 dari 4 (int) 🔒 |
| 📘 stack | `0x103` | `00000000` | 🟨 dipakai | a | 4 dari 4 (int) 🔒 |
| 📘 stack | `0x104` | `00000010` | 🟦 dipakai | **b = 2** | 1 dari 4 (int) |
| 📘 stack | `0x105` | `00000000` | 🟦 dipakai | b | 2 dari 4 (int) 🔒 |
| 📘 stack | `0x106` | `00000000` | 🟦 dipakai | b | 3 dari 4 (int) 🔒 |
| 📘 stack | `0x107` | `00000000` | 🟦 dipakai | b | 4 dari 4 (int) 🔒 |
| 📘 stack | `0x108` | `????????` | 🟩 free 👈 |  |  |

### Langkah 3: `Hitung` selesai

Mundur 4 byte: `0x108` - 4 = `0x104`. Isi address-nya tidak disentuh.

| Area&emsp;&emsp; | Address&emsp;&emsp; | Value&emsp;&emsp;&emsp;&emsp; | Status&emsp;&emsp;&emsp; | Milik&emsp;&emsp;&emsp; | Byte ke-&emsp;&emsp; |
|:---|:---|:---|:---|:---|:---|
| 📘 stack | `0x100` | `00000001` | 🟨 dipakai | **a = 1** | 1 dari 4 (int) |
| 📘 stack | `0x101` | `00000000` | 🟨 dipakai | a | 2 dari 4 (int) 🔒 |
| 📘 stack | `0x102` | `00000000` | 🟨 dipakai | a | 3 dari 4 (int) 🔒 |
| 📘 stack | `0x103` | `00000000` | 🟨 dipakai | a | 4 dari 4 (int) 🔒 |
| 📘 stack | `0x104` | `00000010` | 🟩 free 👈 | sisa dari b (garbage value) |  |
| 📘 stack | `0x105` | `00000000` | 🟩 free | sisa dari b (garbage value) |  |
| 📘 stack | `0x106` | `00000000` | 🟩 free | sisa dari b (garbage value) |  |
| 📘 stack | `0x107` | `00000000` | 🟩 free | sisa dari b (garbage value) |  |
| 📘 stack | `0x108` | `????????` | 🟩 free |  |  |

Value lama `b` masih ada, tetapi sudah menjadi garbage value. Ia baru berubah saat ditimpa variable lain.

## Cara menghitung

```
saat method berjalan  : stack pointer + total byte semua variable
saat method selesai   : stack pointer - total byte yang sama
```

Contoh: stack pointer `0x80`, method berisi satu `long` dan satu array.

```
long           = 8 byte
variable array = 8 byte   (hanya address, isinya di heap)
total          = 16 byte = 0x10

berjalan : 0x80 + 0x10 = 0x90
selesai  : 0x90 - 0x10 = 0x80
```

## Jangan tertukar

Kalau yang dipakai `0x80` sampai `0x8F`, stack pointer berisi **`0x90`**, bukan `0x8F`. Yang dicatat adalah free pertama, bukan yang terakhir dipakai.

## Siapa yang menghitung?

Compiler menghitung total byte-nya dan menulis perintahnya. CPU hanya menjalankannya.

Di C#, ada dua tahap: compiler C# menerjemahkan saat build, lalu **JIT compiler** mengubahnya menjadi perintah CPU tepat sebelum method dipakai pertama kali. Ukuran stack dihitung di tahap JIT.

## Catatan

Contoh ini disederhanakan. Di komputer asli, stack biasanya bertambah ke arah address yang lebih kecil, dan ada data tambahan untuk setiap method.

## Yang perlu diingat

- Stack pointer hanya satu angka, bukan catatan riwayat.
- Membersihkan stack cukup dengan memundurkan stack pointer.

## Definisi (untuk interview)

- **Stack pointer** adalah register CPU yang menyimpan address puncak stack. Alokasi dan pembebasan di stack dilakukan dengan menggeser nilainya.
  - *English:* The **stack pointer** is a CPU register that holds the address of the top of the stack. Stack space is allocated and freed by moving its value.

---

[Sebelumnya](04-stack-dan-heap.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](06-garbage-collector.md)
