# 22.1 Process dan Thread

- **Process:** program yang sedang berjalan, dengan memorinya sendiri.
- **Thread:** jalur yang mengerjakan perintah di dalam process. Setiap process punya minimal satu.

|&emsp;&emsp; | Process&emsp;&emsp; | Thread |
|:---|:---|:---|
| Heap | sendiri | dipakai **bersama** dalam satu process |
| Stack | | setiap thread punya **sendiri** |
| Kalau rusak | biasanya process lain aman | bisa mematikan seluruh process |

## Dihubungkan dengan yang sudah kamu tahu

Setiap thread punya stack, stack pointer, dan program counter sendiri. Jadi setiap thread bisa berada di method yang berbeda pada saat yang sama.

```csharp
Thread t = new Thread(() => Console.WriteLine("dari thread lain"));
t.Start();
t.Join();                          // tunggu sampai selesai
Console.WriteLine("selesai");
```

## Satu core, banyak thread

Satu core umumnya mengerjakan satu thread pada satu saat. Kalau thread-nya lebih banyak, sistem operasi menggilirnya dengan sangat cepat, sehingga terlihat bersamaan. Saat berganti, isi register disimpan dulu, lalu dikembalikan nanti. Ini disebut **context switch**.

(Beberapa CPU punya core yang bisa memegang dua thread sekaligus.)

## Kenapa memakai banyak thread?

- Mengerjakan perhitungan berat di beberapa core sekaligus.
- Menjaga tampilan tetap responsif saat ada pekerjaan lama.

## Yang perlu diingat

- Stack sendiri-sendiri, heap bersama. Inilah sumber [race condition](03-race-condition.md).
- Di C#, `Thread` jarang dibuat langsung. Biasanya memakai `Task`.

## Definisi (untuk interview)

- **Process** adalah program yang sedang berjalan dengan ruang address sendiri.
  - *English:* A **process** is a running program with its own address space.
- **Thread** adalah unit eksekusi terkecil yang dijadwalkan sistem operasi. Thread dalam satu process berbagi heap, tetapi masing-masing punya stack dan register sendiri.
  - *English:* A **thread** is the smallest unit of execution scheduled by the operating system. Threads in the same process share the heap, but each has its own stack and registers.

---

[Sebelumnya](../../2-menengah/bab-21-sistem-operasi/06-file-system.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](02-async-dan-await.md)
