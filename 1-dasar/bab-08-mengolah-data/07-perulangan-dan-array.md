# 8.7 Perulangan dan Array

> **Ibaratnya:** Seperti memeriksa telur satu per satu, dari lubang pertama sampai terakhir.

Array berisi banyak value, dan perulangan mengunjunginya satu per satu.

```csharp
int[] x = { 2, 4, 3 };

for (int i = 0; i < x.Length; i++)
{
    Console.WriteLine(x[i]);
}
```

Kenapa `i = 0` dan `i < x.Length`? Karena index mulai dari 0, dan Length 3 berarti index terakhirnya 2. Kalau ditulis `i <= x.Length`, program mencoba `x[3]` dan error.

## foreach: lebih singkat

```csharp
int[] x = { 2, 4, 3 };

foreach (int n in x)
{
    Console.WriteLine(n);
}
```

Pakai `foreach` kalau hanya butuh value-nya. Pakai `for` kalau butuh index atau ingin mengubah isinya.

## Pola yang sering dipakai

**Menjumlahkan:**

```csharp
int[] x = { 2, 4, 3 };
int total = 0;
foreach (int n in x)
{
    total += n;
}
Console.WriteLine(total);        // 9
```

**Mencari yang terbesar:**

```csharp
int[] x = { 2, 4, 3 };
int terbesar = x[0];
foreach (int n in x)
{
    if (n > terbesar)
    {
        terbesar = n;
    }
}
Console.WriteLine(terbesar);     // 4
```

## Yang perlu diingat

- Mulai dari 0, berhenti sebelum Length.
- Siapkan variable penampung **sebelum** perulangan.

## Definisi (untuk interview)

- **Iterasi** (*iteration*) adalah satu putaran dalam perulangan. **Traversal** adalah mengunjungi setiap elemen sebuah kumpulan data satu per satu.
  - *English:* An **iteration** is one pass through a loop. **Traversal** is visiting each element of a collection one by one.
- **foreach** adalah perulangan C# yang mengunjungi setiap elemen tanpa perlu mengurus index.
  - *English:* **foreach** is a C# loop that visits each element without needing to manage an index.

---

[Sebelumnya](06-perulangan.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](08-mengolah-tulisan.md)
