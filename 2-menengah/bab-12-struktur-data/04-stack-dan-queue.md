# 12.4 Stack dan Queue

Dua struktur data yang membatasi urutan keluar masuk.

|&emsp;&emsp; | Aturan&emsp;&emsp; | Ibaratnya |
|:---|:---|:---|
| **Stack** | terakhir masuk, pertama keluar | tumpukan piring |
| **Queue** | pertama masuk, pertama keluar | antrean kasir |

```csharp
Stack<int> s = new Stack<int>();
s.Push(1);
s.Push(2);
Console.WriteLine(s.Pop());         // 2

Queue<int> q = new Queue<int>();
q.Enqueue(1);
q.Enqueue(2);
Console.WriteLine(q.Dequeue());     // 1
```

Semua perintah ini O(1).

## Dipakai untuk apa?

- **Stack:** tombol undo, tombol kembali di browser, memeriksa pasangan kurung.
- **Queue:** antrean cetak, tugas yang dikerjakan berurutan.

## Hubungannya dengan stack di memori

Aturannya sama. Method yang terakhir dipanggil adalah yang pertama selesai. Bedanya, stack di memori diatur CPU dan compiler, sedangkan `Stack<T>` adalah object biasa di heap.

## Yang perlu diingat

- Stack: `Push` dan `Pop`. Queue: `Enqueue` dan `Dequeue`.

## Definisi (untuk interview)

- **Stack** adalah struktur data LIFO (*Last In, First Out*): yang terakhir masuk, pertama keluar.
  - *English:* A **stack** is a LIFO (Last In, First Out) data structure: the last item added is the first one removed.
- **Queue** adalah struktur data FIFO (*First In, First Out*): yang pertama masuk, pertama keluar.
  - *English:* A **queue** is a FIFO (First In, First Out) data structure: the first item added is the first one removed.

---

[Sebelumnya](03-linked-list.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](05-hash-table.md)
