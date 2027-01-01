# 12.6 Tree dan Binary Search Tree

**Tree** adalah data bertingkat, seperti folder di dalam folder. Setiap node bisa punya beberapa anak.

```
        8          <- root (paling atas)
      /   \
     3     10
    / \      \
   1   6      14   <- yang tidak punya anak disebut leaf
```

## Binary search tree

Setiap node punya paling banyak dua anak, dengan aturan:

- anak **kiri** lebih kecil
- anak **kanan** lebih besar

Mencari 6: mulai dari 8, lebih kecil jadi ke kiri. Di 3, lebih besar jadi ke kanan. Ketemu. Setiap langkah membuang kira-kira separuh sisanya, jadi **O(log n)**.

```csharp
Node akar = new Node(8);
foreach (int n in new[] { 3, 10, 1, 6, 14 })
{
    Tambah(akar, n);
}
Cetak(akar);                 // 1 3 6 8 10 14
Console.WriteLine();

void Tambah(Node node, int isi)
{
    if (isi < node.Isi)
    {
        if (node.Kiri == null) node.Kiri = new Node(isi);
        else Tambah(node.Kiri, isi);
    }
    else
    {
        if (node.Kanan == null) node.Kanan = new Node(isi);
        else Tambah(node.Kanan, isi);
    }
}

void Cetak(Node? node)
{
    if (node == null) return;
    Cetak(node.Kiri);
    Console.Write(node.Isi + " ");
    Cetak(node.Kanan);
}

class Node(int isi)
{
    public int Isi = isi;
    public Node? Kiri;
    public Node? Kanan;
}
```

Mencetak kiri, diri sendiri, lalu kanan menghasilkan data **terurut**.

## Kelemahannya

Kalau data dimasukkan sudah terurut (1, 2, 3, 4), tree menjadi garis lurus dan pencariannya O(n). Karena itu ada tree yang menyeimbangkan diri. `SortedDictionary` di C# memakai jenis ini.

## Yang perlu diingat

- Tree dan recursion berpasangan: setiap anak juga sebuah tree.

## Definisi (untuk interview)

- **Tree** adalah struktur data bertingkat yang terdiri dari node, dengan satu root dan tanpa siklus.
  - *English:* A **tree** is a hierarchical data structure made of nodes, with a single root and no cycles.
- **Binary search tree** adalah binary tree dengan aturan: semua nilai di kiri lebih kecil dan semua nilai di kanan lebih besar dari node-nya. Pencarian O(log n) jika seimbang, terburuk O(n).
  - *English:* A **binary search tree** is a binary tree in which all values on the left are smaller and all values on the right are larger than the node. Search is O(log n) when balanced and O(n) in the worst case.

---

[Sebelumnya](05-hash-table.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](07-priority-queue.md)
