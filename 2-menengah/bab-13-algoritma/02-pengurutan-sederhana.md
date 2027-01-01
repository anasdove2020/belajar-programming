# 13.2 Pengurutan Sederhana

Tiga cara dasar. Semuanya **O(n²)**, jadi hanya cocok untuk data kecil, tetapi bagus untuk melatih perulangan.

## Bubble sort: tukar tetangga yang salah urutan

```csharp
int[] x = { 4, 2, 3, 1 };

for (int i = 0; i < x.Length - 1; i++)
{
    for (int j = 0; j < x.Length - 1 - i; j++)
    {
        if (x[j] > x[j + 1])
        {
            int simpan = x[j];
            x[j] = x[j + 1];
            x[j + 1] = simpan;
        }
    }
    Console.WriteLine(string.Join(" ", x));
}
```

```
putaran 1 : 2 3 1 4     <- 4 sudah di tempatnya
putaran 2 : 2 1 3 4
putaran 3 : 1 2 3 4
```

**Kenapa butuh variable `simpan`?** Karena `x[j] = x[j + 1]` menimpa value lama. Tanpa disimpan dulu, value itu hilang.

## Selection sort: cari yang terkecil, taruh di depan

```
4 2 3 1  ->  terkecil 1, tukar dengan 4  ->  1 2 3 4
```

## Insertion sort: sisipkan ke tempat yang benar

Seperti menyusun kartu di tangan. Setiap kartu baru disisipkan di antara yang sudah rapi. Cepat kalau datanya **sudah hampir terurut**, yaitu mendekati O(n).

## Yang perlu diingat

- Untuk pekerjaan nyata, pakai `Array.Sort` atau `List.Sort`.

## Definisi (untuk interview)

- **Sorting** adalah menyusun data menurut urutan tertentu.
  - *English:* **Sorting** is arranging data in a particular order.
- **Bubble sort** menukar elemen bersebelahan yang salah urut secara berulang. **Selection sort** mencari yang terkecil dari sisa data di setiap putaran. **Insertion sort** menyisipkan setiap elemen ke bagian yang sudah terurut. Ketiganya O(n²) pada kasus rata-rata.
  - *English:* **Bubble sort** repeatedly swaps adjacent elements that are out of order. **Selection sort** finds the smallest remaining element in each pass. **Insertion sort** inserts each element into the already sorted part. All three are O(n²) on average.

---

[Sebelumnya](01-pencarian.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](03-pengurutan-cepat.md)
