# 12.5 Hash Table

**Hash table** mencari data berdasarkan **kunci**, bukan index, dan sangat cepat.

```csharp
Dictionary<string, int> umur = new Dictionary<string, int>();
umur["budi"] = 20;
umur["ani"] = 25;

Console.WriteLine(umur["ani"]);                 // 25
Console.WriteLine(umur.ContainsKey("citra"));   // False
```

## Kenapa cepat?

Kuncinya diubah menjadi angka oleh **hash function**. Angka itu langsung menunjukkan tempatnya di dalam array.

```
"ani"  --hash-->  misalnya 58  --58 % 8-->  tempat 2
```

Tidak perlu memeriksa satu per satu. Rata-rata **O(1)**, walaupun isinya sejuta.

## Kalau dua kunci mendapat tempat yang sama?

Itu disebut **collision**, dan wajar terjadi. Keduanya disimpan di tempat yang sama secara berantai, lalu kuncinya dibandingkan untuk memilih yang benar.

## HashSet

Hanya kunci, tanpa nilai. Cocok untuk "apakah ini sudah pernah ada?"

```csharp
HashSet<int> pernah = new HashSet<int>();
Console.WriteLine(pernah.Add(4));     // True, baru
Console.WriteLine(pernah.Add(4));     // False, sudah ada
```

## Yang perlu diingat

- Mencari berdasarkan kunci: `Dictionary`.
- Kunci tidak boleh kembar.
- Jangan mengandalkan urutan isinya.

## Definisi (untuk interview)

- **Hash table** adalah struktur data pasangan key-value yang memakai hash function untuk menentukan tempat penyimpanan. Pencarian rata-rata O(1), terburuk O(n).
  - *English:* A **hash table** is a key-value data structure that uses a hash function to decide where to store each entry. Lookup is O(1) on average and O(n) in the worst case.
- **Collision** adalah keadaan ketika dua key berbeda mendapat tempat yang sama.
  - *English:* A **collision** occurs when two different keys are mapped to the same slot.

---

[Sebelumnya](04-stack-dan-queue.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](06-tree.md)
