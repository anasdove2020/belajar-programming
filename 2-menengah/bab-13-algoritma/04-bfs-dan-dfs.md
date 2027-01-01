# 13.4 BFS dan DFS

Dua cara mengunjungi semua node.

|&emsp;&emsp; | Caranya&emsp;&emsp; | Struktur data |
|:---|:---|:---|
| **BFS** | yang dekat dulu, melebar | queue |
| **DFS** | satu jalur sampai habis, baru mundur | stack atau recursion |

```csharp
var graph = new Dictionary<string, string[]>
{
    ["A"] = new[] { "B", "C" },
    ["B"] = new[] { "A", "D" },
    ["C"] = new[] { "A", "D" },
    ["D"] = new[] { "B", "C" },
};

Bfs("A");                                   // A B C D
Dfs("A", new HashSet<string>());            // A B D C
Console.WriteLine();

void Bfs(string mulai)
{
    var antre = new Queue<string>();
    var sudah = new HashSet<string> { mulai };
    antre.Enqueue(mulai);

    while (antre.Count > 0)
    {
        string n = antre.Dequeue();
        Console.Write(n + " ");
        foreach (string t in graph[n])
        {
            if (sudah.Add(t)) antre.Enqueue(t);
        }
    }
    Console.WriteLine();
}

void Dfs(string n, HashSet<string> sudah)
{
    if (!sudah.Add(n)) return;
    Console.Write(n + " ");
    foreach (string t in graph[n]) Dfs(t, sudah);
}
```

`sudah` mencatat node yang pernah dikunjungi, supaya tidak berputar tanpa henti.

## Kapan memakai yang mana?

- **BFS:** mencari jalur dengan langkah paling sedikit.
- **DFS:** memeriksa semua kemungkinan, atau menelusuri folder.

## Yang perlu diingat

- Bedanya hanya queue atau stack.
- Selalu catat yang sudah dikunjungi.

## Definisi (untuk interview)

- **BFS** (*Breadth-First Search*) adalah penelusuran graph yang mengunjungi semua tetangga terdekat dulu, memakai queue. Pada graph tanpa bobot, BFS menemukan jalur terpendek.
  - *English:* **BFS** (Breadth-First Search) is a graph traversal that visits all the nearest neighbors first, using a queue. In an unweighted graph, it finds the shortest path.
- **DFS** (*Depth-First Search*) adalah penelusuran yang masuk sedalam mungkin sebelum mundur, memakai stack atau recursion.
  - *English:* **DFS** (Depth-First Search) is a traversal that goes as deep as possible before backtracking, using a stack or recursion.

---

[Sebelumnya](03-pengurutan-cepat.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](05-two-pointers-dan-sliding-window.md)
