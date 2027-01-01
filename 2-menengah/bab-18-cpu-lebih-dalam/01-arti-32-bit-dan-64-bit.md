# 18.1 Arti 32 Bit dan 64 Bit

> **Ibaratnya:** Nomor loker dengan 2 angka hanya cukup untuk 100 nomor. Dengan 4 angka, cukup untuk 10.000.

Pada CPU, **32 bit** atau **64 bit** terutama berarti ukuran register dan ukuran address.

|&emsp;&emsp; | 32 bit&emsp;&emsp; | 64 bit |
|:---|:---|:---|
| Ukuran register utama | 4 byte | 8 byte |
| Ukuran address | 4 byte | 8 byte |
| Memori yang bisa ditunjuk | 4 GB | jauh lebih besar |

## Dari mana angka 4 GB?

32 bit punya 4.294.967.296 pola. Satu pola menunjuk satu byte, jadi hasilnya 4 GB.

Inilah alasan utama orang pindah ke 64 bit: RAM 4 GB sudah tidak cukup.

CPU 64 bit sekarang umumnya belum memakai semua 64 bit-nya untuk address, tetapi jumlahnya sudah lebih dari cukup.

## Membuktikannya

```csharp
Console.WriteLine(IntPtr.Size);     // 8 di program 64 bit
```

Itulah kenapa variable array dan object di catatan ini selalu 8 byte.

## Apakah `int` ikut menjadi 8 byte?

Tidak. Di C#, `int` selalu 4 byte. Yang berubah hanya ukuran address.

## Yang perlu diingat

- 64 bit = address dan register 8 byte.

## Definisi (untuk interview)

- **Prosesor 64 bit** adalah prosesor yang register umum dan address virtualnya berukuran 64 bit, sehingga program bisa memakai memori jauh di atas batas 4 GB milik address 32 bit. Dalam praktik, CPU biasanya baru memakai sebagian bit address itu, misalnya 48.
  - *English:* A **64-bit processor** has 64-bit general-purpose registers and virtual addresses, so programs can use far more than the 4 GB limit of 32-bit addresses. In practice, CPUs usually use only some of those address bits, such as 48.

---

[Sebelumnya](../bab-17-hardware-lebih-dalam/07-layar-dan-gpu.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](02-register-di-x64.md)
