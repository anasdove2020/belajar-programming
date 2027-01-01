# 23.6 Atomic dan Memory Ordering

> **Ibaratnya:** Atomic seperti transfer uang: terjadi seluruhnya, atau tidak sama sekali. Tidak ada yang bisa melihat setengah jadi.

## Operasi atomic

`total++` terdiri dari baca, tambah, tulis. Di antaranya, thread lain bisa masuk. Operasi **atomic** tidak bisa disela.

```csharp
int total = 0;
Parallel.For(0, 1000, i => { Interlocked.Increment(ref total); });
Console.WriteLine(total);          // 1000
```

CPU menyediakan perintah khusus untuk ini. Di x64, caranya dengan awalan `lock`.

## Compare-and-swap

"Kalau isinya masih 1, ganti menjadi 2. Kalau sudah berubah, jangan."

```csharp
int a = 1;
int lama = Interlocked.CompareExchange(ref a, 2, 1);
Console.WriteLine($"{lama} {a}");     // 1 2
```

Dari perintah ini dibuat struktur data tanpa lock.

## Memory ordering

Compiler dan CPU boleh menukar urutan, selama thread itu sendiri tidak merasakannya. **Thread lain bisa merasakannya.**

```csharp
// thread A
data = 4;
siap = true;

// thread B
if (siap) Console.WriteLine(data);     // belum tentu 4
```

| Cara mengatasinya&emsp;&emsp; | Kapan |
|:---|:---|
| `lock` | pilihan utama, paling mudah benar |
| `Volatile.Write` dan `Volatile.Read` | satu penanda sederhana |
| `Interlocked` | satu angka |

x64 cukup ketat menjaga urutan, sedangkan ARM lebih longgar. Jadi kode yang salah bisa tampak benar di laptop, lalu gagal di HP.

## Yang perlu diingat

- Atomic = tidak bisa dilihat setengah jadi.
- Kalau ragu, pakai `lock`.

## Definisi (untuk interview)

- **Atomic operation** adalah operasi yang terlihat terjadi sekaligus, tanpa keadaan setengah jadi yang bisa dilihat thread lain.
  - *English:* An **atomic operation** appears to happen all at once, with no partial state visible to other threads.
- **Memory ordering** adalah aturan tentang urutan operasi memori yang boleh terlihat oleh thread lain.
  - *English:* **Memory ordering** is the set of rules about the order in which memory operations may become visible to other threads.
- **Memory barrier** adalah instruksi yang membatasi penukaran urutan operasi memori.
  - *English:* A **memory barrier** is an instruction that restricts the reordering of memory operations.

---

[Sebelumnya](05-cache-coherence-dan-false-sharing.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](07-cpu-dan-gpu.md)
