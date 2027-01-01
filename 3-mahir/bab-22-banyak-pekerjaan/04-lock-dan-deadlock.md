# 22.4 Lock dan Deadlock

**Lock** memastikan hanya satu thread yang boleh masuk ke suatu bagian kode.

```csharp
int total = 0;
object kunci = new object();

Parallel.For(0, 1_000_000, i =>
{
    lock (kunci)
    {
        total++;
    }
});

Console.WriteLine(total);          // 1000000
```

Thread lain menunggu sampai kuncinya dilepas. Hasilnya selalu benar, tetapi lebih lambat karena harus antre.

## Deadlock

Dua thread saling menunggu selamanya.

| Langkah&emsp;&emsp; | Thread A&emsp;&emsp; | Thread B |
|:---|:---|:---|
| 1 | memegang kunci 1 | |
| 2 | | memegang kunci 2 |
| 3 | menunggu kunci 2 | |
| 4 | | menunggu kunci 1 |

Tidak ada yang bisa maju. Program tidak error, hanya **diam**.

## Cara mencegah

1. Selalu ambil kunci dalam **urutan yang sama**.
2. Pegang kunci sesingkat mungkin.
3. Hindari memegang dua kunci sekaligus.

## Alat lain

| Alat&emsp;&emsp; | Kapan |
|:---|:---|
| `Interlocked` | satu angka sederhana |
| `ConcurrentDictionary` | dictionary yang dipakai banyak thread |
| `SemaphoreSlim` | butuh `await` di dalamnya |

`await` tidak boleh dipakai di dalam `lock`.

## Yang perlu diingat

- Semua kode yang menyentuh data itu harus memakai kunci yang **sama**.

## Definisi (untuk interview)

- **Lock** (*mutual exclusion*) adalah mekanisme yang memastikan hanya satu thread yang masuk ke critical section pada satu waktu.
  - *English:* A **lock** (mutual exclusion) is a mechanism that ensures only one thread enters a critical section at a time.
- **Deadlock** adalah keadaan ketika dua thread atau lebih saling menunggu resource yang dipegang yang lain, sehingga tidak ada yang bisa lanjut.
  - *English:* A **deadlock** occurs when two or more threads wait for resources held by each other, so none of them can continue.

---

[Sebelumnya](03-race-condition.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](../bab-23-cpu-mahir/01-pipeline.md)
