# 18.3 CPU Cache

RAM sebenarnya lambat bagi CPU. Karena itu CPU punya memori kecil yang jauh lebih cepat, yaitu **cache**.

| Tempat&emsp;&emsp; | Kira-kira ukurannya&emsp;&emsp; | Kira-kira waktunya |
|:---|:---|:---|
| Register | ratusan byte | kurang dari 1 ns |
| Cache L1 | puluhan KB | 1 ns |
| Cache L2 | ratusan KB sampai beberapa MB | 4 ns |
| Cache L3 | puluhan MB | 10 sampai 40 ns |
| RAM | puluhan GB | 100 ns |

Angkanya berbeda di setiap CPU. Yang penting perbandingannya.

## Cache line

CPU tidak mengambil 1 byte saja, tetapi satu blok yang disebut **cache line**, umumnya **64 byte**.

Jadi saat membaca `x[0]`, `int` di sekitarnya ikut terbawa. Satu blok memuat 16 `int`. Saat `x[1]` dibutuhkan, biasanya sudah ada di cache.

## Kenapa array cepat?

|&emsp;&emsp; | Susunan di RAM&emsp;&emsp; | Akibatnya |
|:---|:---|:---|
| Array `int` | berjejer | sekali ambil dapat 16 data |
| Linked list | bisa tersebar | bisa harus ke RAM untuk setiap data |

Keduanya O(n), tetapi array bisa beberapa kali lebih cepat.

## Contoh pada array dua dimensi

```csharp
for (int i = 0; i < n; i++)
    for (int j = 0; j < n; j++)
        total += x[i, j];      // cepat: mengikuti urutan di RAM

for (int j = 0; j < n; j++)
    for (int i = 0; i < n; i++)
        total += x[i, j];      // lebih lambat: melompat-lompat
```

## Yang perlu diingat

- Data yang berjejer dan dibaca berurutan adalah yang paling cepat.

## Definisi (untuk interview)

- **CPU cache** adalah memori kecil dan cepat di dalam prosesor yang menyimpan salinan data dari RAM yang sering atau baru dipakai. Biasanya bertingkat: L1, L2, L3.
  - *English:* A **CPU cache** is small, fast memory inside the processor that stores copies of frequently or recently used data from RAM. It usually has several levels: L1, L2, and L3.
- **Locality of reference** adalah kecenderungan program memakai ulang data yang sama (*temporal*) atau data yang berdekatan (*spatial*).
  - *English:* **Locality of reference** is the tendency of programs to reuse the same data (temporal locality) or nearby data (spatial locality).

---

[Sebelumnya](02-register-di-x64.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](../bab-19-kode-mesin-dan-compiler/01-kode-mesin.md)
