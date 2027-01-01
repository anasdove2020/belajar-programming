# 13.3 Pengurutan Cepat

Keduanya memakai ide **bagi, selesaikan, gabungkan**, dan memakai recursion.

## Merge sort

Bagi dua terus sampai tersisa satu, lalu gabungkan sambil diurutkan.

```
[4 2 3 1]
[4 2]    [3 1]
[4] [2]  [3] [1]
[2 4]    [1 3]
[1 2 3 4]
```

```csharp
int[] hasil = Urut(new[] { 4, 2, 3, 1 });
Console.WriteLine(string.Join(" ", hasil));     // 1 2 3 4

int[] Urut(int[] x)
{
    if (x.Length <= 1) return x;

    int tengah = x.Length / 2;
    int[] a = Urut(x[..tengah]);
    int[] b = Urut(x[tengah..]);

    int[] gabung = new int[x.Length];
    int i = 0, j = 0;
    for (int k = 0; k < gabung.Length; k++)
    {
        if (j >= b.Length || (i < a.Length && a[i] <= b[j]))
        {
            gabung[k] = a[i];
            i++;
        }
        else
        {
            gabung[k] = b[j];
            j++;
        }
    }
    return gabung;
}
```

(`x[..tengah]` artinya salinan dari awal sampai sebelum `tengah`.)

## Quick sort

Pilih satu angka sebagai **pivot**. Yang lebih kecil ke kiri, yang lebih besar ke kanan. Ulangi untuk masing-masing sisi.

## Perbandingan

|&emsp;&emsp; | Rata-rata&emsp;&emsp; | Terburuk&emsp;&emsp; | Memori tambahan |
|:---|:---|:---|:---|
| Merge sort | O(n log n) | O(n log n) | sebesar datanya |
| Quick sort | O(n log n) | O(n²) | sedikit |

`Array.Sort` di .NET menggabungkan beberapa cara, supaya kasus terburuknya tetap O(n log n).

## Yang perlu diingat

- O(n log n) untuk 1 juta data: sekitar 20 juta langkah. O(n²): 1 triliun.

## Definisi (untuk interview)

- **Divide and conquer** adalah teknik memecah masalah menjadi bagian kecil, menyelesaikannya, lalu menggabungkan hasilnya.
  - *English:* **Divide and conquer** is a technique that splits a problem into smaller parts, solves them, and combines the results.
- **Merge sort** membagi dua data, mengurutkan keduanya, lalu menggabungkannya, selalu O(n log n).
  - *English:* **Merge sort** splits the data in half, sorts both halves, and merges them. It is always O(n log n).
- **Quick sort** membagi data berdasarkan pivot, rata-rata O(n log n) dan terburuk O(n²).
  - *English:* **Quick sort** partitions the data around a pivot. It is O(n log n) on average and O(n²) in the worst case.

---

[Sebelumnya](02-pengurutan-sederhana.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](04-bfs-dan-dfs.md)
