# 13.1 Pencarian

## Linear search: periksa satu per satu

```csharp
int[] x = { 4, 2, 7, 1 };
Console.WriteLine(Cari(x, 7));     // 2

int Cari(int[] data, int target)
{
    for (int i = 0; i < data.Length; i++)
    {
        if (data[i] == target)
        {
            return i;
        }
    }
    return -1;                     // tidak ketemu
}
```

**O(n)**. Bisa dipakai pada data apa saja.

## Binary search: buang separuh setiap langkah

Syaratnya data **sudah terurut**. Seperti mencari kata di kamus: buka tengahnya, lalu tentukan ke kiri atau ke kanan.

```csharp
int[] x = { 1, 3, 5, 7, 9, 11 };
Console.WriteLine(Cari(x, 9));     // 4

int Cari(int[] data, int target)
{
    int kiri = 0;
    int kanan = data.Length - 1;

    while (kiri <= kanan)
    {
        int tengah = kiri + (kanan - kiri) / 2;

        if (data[tengah] == target) return tengah;
        if (data[tengah] < target) kiri = tengah + 1;
        else kanan = tengah - 1;
    }
    return -1;
}
```

| Putaran&emsp;&emsp; | kiri&emsp;&emsp; | kanan&emsp;&emsp; | tengah&emsp;&emsp; | isinya |
|:---|:---|:---|:---|:---|
| 1 | 0 | 5 | 2 | 5, terlalu kecil |
| 2 | 3 | 5 | 4 | 9, ketemu |

**O(log n)**: 1 juta data cukup sekitar 20 langkah.

## Kenapa bukan (kiri + kanan) / 2?

Kalau keduanya sangat besar, jumlahnya bisa melewati batas `int` dan terjadi **overflow**.

## Yang perlu diingat

- Tidak terurut: linear. Terurut: binary.
- Kalau hanya mencari sekali, mengurutkan dulu justru lebih lambat.

## Definisi (untuk interview)

- **Linear search** adalah pencarian dengan memeriksa elemen satu per satu, O(n).
  - *English:* **Linear search** checks elements one by one, in O(n).
- **Binary search** adalah pencarian pada data terurut dengan membagi dua wilayah pencarian di setiap langkah, O(log n).
  - *English:* **Binary search** searches sorted data by halving the search range at each step, in O(log n).

---

[Sebelumnya](../bab-12-struktur-data/08-graph.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](02-pengurutan-sederhana.md)
