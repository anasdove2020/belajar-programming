# 12.7 Heap dan Priority Queue

**Priority queue** adalah antrean yang mendahulukan **yang paling penting**, bukan yang datang lebih dulu. Seperti ruang gawat darurat.

```csharp
PriorityQueue<string, int> antre = new PriorityQueue<string, int>();
antre.Enqueue("batuk", 3);
antre.Enqueue("kecelakaan", 1);
antre.Enqueue("demam", 2);

Console.WriteLine(antre.Dequeue());     // kecelakaan
Console.WriteLine(antre.Dequeue());     // demam
```

Di C#, angka **terkecil** keluar lebih dulu.

## Cara kerjanya

Di dalamnya ada tree bernama **heap**, dengan satu aturan: setiap induk lebih kecil atau sama dengan anaknya. Jadi yang terkecil selalu di paling atas.

```
      1
     / \
    3   2
```

| Yang dilakukan&emsp;&emsp; | Big O |
|:---|:---|
| Melihat yang terkecil | O(1) |
| Memasukkan | O(log n) |
| Mengambil yang terkecil | O(log n) |

## Jangan tertukar

| Istilah&emsp;&emsp; | Artinya |
|:---|:---|
| Heap di **memori** | area RAM untuk object dan array |
| Heap di **struktur data** | tree dengan yang terkecil di atas |

Hanya namanya yang sama.

## Yang perlu diingat

- Pakai kalau berkali-kali butuh "yang terkecil" atau "yang terpenting".

## Definisi (untuk interview)

- **Priority queue** adalah struktur data yang mengeluarkan elemen berdasarkan prioritas, bukan urutan masuk.
- **Heap** (struktur data) adalah tree yang setiap induknya selalu lebih kecil (*min-heap*) atau lebih besar (*max-heap*) atau sama dengan anaknya. Menambah dan mengambil O(log n). Ini berbeda dari heap sebagai area memori.

---

[Sebelumnya](06-tree.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](08-graph.md)
