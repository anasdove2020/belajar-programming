# 6.6 Garbage Collector

> **Ibaratnya:** Seperti petugas kebersihan yang mengambil barang yang sudah tidak dipakai siapa pun.

**Garbage collector** adalah bagian dari .NET yang membersihkan **heap**.

## Kapan sebuah blok boleh dibersihkan?

Saat tidak ada lagi yang menyimpan address-nya.

```csharp
void Hitung()
{
    int[] data = { 1, 2 };
}
```

| Kejadian&emsp;&emsp;&emsp;&emsp; | Stack&emsp;&emsp;&emsp;&emsp; | Heap |
|:---|:---|:---|
| `Hitung` berjalan | `data` berisi address | Length, 1, 2 |
| `Hitung` selesai | `data` langsung free | masih ada, tidak ditunjuk siapa pun |
| Garbage collector berjalan | - | menjadi free |

Kalau masih ada variable lain yang menunjuk, isinya **tidak** dibersihkan.

## Bagaimana ia tahu?

1. Mulai dari variable yang masih dipakai program.
2. Ikuti address di dalamnya, lalu tandai blok yang ditemukan sebagai masih dipakai.
3. Blok yang tidak pernah ditandai berarti boleh dibersihkan.

Compiler mencatat variable mana yang berisi address, jadi `int` yang nilainya kebetulan 1280 tidak akan dikira address `0x500`.

Setiap blok di heap juga punya penanda tipe. Bersama Length, garbage collector jadi tahu ukuran blok itu.

## Kapan berjalan?

.NET yang menentukan, biasanya saat program butuh memori lagi. Program kecil bisa selesai tanpa pernah menjalankannya. Saat program ditutup, semua memorinya diambil kembali oleh sistem operasi.

## Jangan tertukar

| Istilah&emsp;&emsp;&emsp;&emsp; | Artinya |
|:---|:---|
| Garbage **value** | sisa bit di address yang free, bisa di stack atau heap |
| Garbage **collector** | pembersih blok di heap yang tidak ditunjuk lagi |

## Kenapa ini penting?

Di bahasa C, programmer harus membersihkan sendiri. Kalau lupa, memori terpakai terus. Masalah itu disebut **memory leak**.

## Yang perlu diingat

- Garbage collector bekerja di heap, bukan di stack.
- Yang dibersihkan adalah blok yang tidak ditunjuk siapa pun.

## Definisi (untuk interview)

- **Garbage collector** (GC) adalah mekanisme manajemen memori otomatis yang membebaskan object di heap yang sudah tidak bisa dijangkau (*unreachable*) oleh program.
  - *English:* The **garbage collector** (GC) is an automatic memory management mechanism that frees heap objects that are no longer reachable by the program.

---

[Sebelumnya](05-stack-pointer.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](07-char-dan-string-di-memori.md)
