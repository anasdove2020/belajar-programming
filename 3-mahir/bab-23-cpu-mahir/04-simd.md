# 23.4 SIMD: Satu Perintah, Banyak Data

> **Ibaratnya:** Stempel dengan 8 gambar. Sekali tekan, langsung 8 gambar tercetak.

**SIMD** singkatan dari *Single Instruction, Multiple Data*.

| Cara&emsp;&emsp; | Perintah untuk menambah 8 `int` |
|:---|:---|
| biasa | 8 kali tambah |
| SIMD 256 bit | 1 kali tambah |

Ada register khusus yang lebar. Register 256 bit memuat 8 `int` sekaligus.

```csharp
using System.Numerics;

int[] a = new int[Vector<int>.Count];
int[] b = new int[Vector<int>.Count];
Array.Fill(a, 1);
Array.Fill(b, 2);

Vector<int> hasil = new Vector<int>(a) + new Vector<int>(b);
Console.WriteLine(hasil[0]);                          // 3
Console.WriteLine(Vector<int>.Count >= 4);            // True, jumlahnya tergantung CPU
```

Satu tanda `+` di sini menjumlahkan semua angka sekaligus.

## Di mana dipakai?

Gambar, suara, video, dan hitungan ilmiah. Semuanya melakukan hitungan sama untuk banyak data.

Banyak method .NET sudah memakainya di dalam, misalnya `Sum` pada array `int` dan pencarian di `Span`. Jadi sering kali kamu mendapat manfaatnya tanpa menulis SIMD sendiri.

## Yang perlu diingat

- SIMD cocok untuk hitungan yang sama pada data yang berjejer.

## Definisi (untuk interview)

- **SIMD** (*Single Instruction, Multiple Data*) adalah pemrosesan paralel yang menerapkan satu instruksi ke beberapa data sekaligus.
  - *English:* **SIMD** (Single Instruction, Multiple Data) is a form of parallel processing that applies one instruction to multiple data items at once.
- **Vectorization** adalah mengubah perhitungan satu per satu menjadi operasi SIMD.
  - *English:* **Vectorization** is converting one-at-a-time calculations into SIMD operations.

---

[Sebelumnya](03-superscalar-dan-out-of-order.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](05-cache-coherence-dan-false-sharing.md)
