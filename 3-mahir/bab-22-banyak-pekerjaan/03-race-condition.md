# 22.3 Race Condition

**Race condition** terjadi saat hasil program tergantung thread mana yang kebetulan lebih dulu.

```csharp
int total = 0;
Parallel.For(0, 1_000_000, i => { total++; });
Console.WriteLine(total);          // sering kurang dari 1000000
```

## Kenapa bisa kurang?

`total++` terlihat satu perintah, padahal tiga langkah: **baca, tambah, tulis**.

| Langkah&emsp;&emsp; | Thread A&emsp;&emsp; | Thread B&emsp;&emsp; | `total` di RAM |
|:---|:---|:---|:---|
| 1 | baca 1 | | 1 |
| 2 | | baca 1 | 1 |
| 3 | tambah, jadi 2 | | 1 |
| 4 | | tambah, jadi 2 | 1 |
| 5 | tulis 2 | | 2 |
| 6 | | tulis 2 | 2 |

Ditambah dua kali, tetapi hasilnya 2, bukan 3. Satu penambahan hilang.

## Kenapa sulit ditemukan?

Hasilnya berbeda setiap kali. Bisa benar 100 kali, lalu salah saat dipakai banyak orang.

## Cara mencegah

1. **Jangan berbagi** data yang berubah. Ini yang terbaik.
2. Pakai data yang **immutable**, seperti `string`.
3. Pakai operasi khusus:

```csharp
int total = 0;
Parallel.For(0, 1_000_000, i => { Interlocked.Increment(ref total); });
Console.WriteLine(total);          // 1000000
```

4. Pakai [lock](04-lock-dan-deadlock.md).

## Yang perlu diingat

- Berbahaya kalau datanya dipakai bersama **dan** ada yang mengubahnya.

## Definisi (untuk interview)

- **Race condition** adalah keadaan ketika hasil program bergantung pada urutan atau waktu kerja beberapa thread yang tidak bisa dipastikan.
  - *English:* A **race condition** occurs when a program's result depends on the unpredictable order or timing of multiple threads.
- **Critical section** adalah bagian kode yang mengakses data bersama dan tidak boleh dijalankan lebih dari satu thread sekaligus.
  - *English:* A **critical section** is a piece of code that accesses shared data and must not be run by more than one thread at a time.

---

[Sebelumnya](02-async-dan-await.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](04-lock-dan-deadlock.md)
