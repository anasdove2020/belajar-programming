# 12.8 Graph

**Graph** adalah titik-titik yang saling terhubung. Contohnya kota dan jalan, atau pertemanan.

```
A --- B
|     |
C --- D
```

| Istilah&emsp;&emsp; | Artinya |
|:---|:---|
| Node | titiknya: A, B, C, D |
| Edge | hubungannya: A - B |
| Berarah | hubungan satu arah, seperti mengikuti seseorang |
| Berbobot | hubungan punya nilai, seperti jarak |

Tree sebenarnya graph juga, tetapi tanpa jalur memutar.

## Menyimpannya

Untuk setiap node, simpan daftar tetangganya:

```csharp
var graph = new Dictionary<string, List<string>>
{
    ["A"] = new List<string> { "B", "C" },
    ["B"] = new List<string> { "A", "D" },
    ["C"] = new List<string> { "A", "D" },
    ["D"] = new List<string> { "B", "C" },
};

Console.WriteLine(string.Join(" ", graph["A"]));     // B C
```

Cara ini disebut **adjacency list**.

## Hati-hati

Karena ada jalur memutar (A, B, D, C, A), catat node yang sudah dikunjungi. Kalau tidak, program berputar tanpa henti. Lihat [BFS dan DFS](../bab-13-algoritma/04-bfs-dan-dfs.md).

## Yang perlu diingat

- Kalau masalahnya tentang **hubungan**, pikirkan graph.

## Definisi (untuk interview)

- **Graph** adalah struktur data yang terdiri dari vertex (node) dan edge (hubungan antar node). Edge-nya bisa berarah atau tidak, dan bisa punya bobot.
  - *English:* A **graph** is a data structure made of vertices (nodes) and edges (connections between them). Edges can be directed or undirected, and can have weights.

---

[Sebelumnya](07-priority-queue.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](../bab-13-algoritma/01-pencarian.md)
