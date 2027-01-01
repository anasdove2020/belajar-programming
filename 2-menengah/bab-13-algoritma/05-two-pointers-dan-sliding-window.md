# 13.5 Two Pointers dan Sliding Window

Dua pola untuk mengubah O(n²) menjadi O(n).

## Two pointers: dua penunjuk yang bergerak

Contoh: di array **terurut**, cari dua angka yang jumlahnya 10.

```csharp
int[] x = { 1, 3, 4, 7, 9 };
int kiri = 0;
int kanan = x.Length - 1;

while (kiri < kanan)
{
    int jumlah = x[kiri] + x[kanan];
    if (jumlah == 10)
    {
        Console.WriteLine($"{x[kiri]} + {x[kanan]}");     // 1 + 9
        break;
    }
    if (jumlah < 10) kiri++;       // terlalu kecil, geser kiri
    else kanan--;                  // terlalu besar, geser kanan
}
```

Setiap langkah membuang satu angka, jadi tidak perlu mencoba semua pasangan.

## Sliding window: jendela yang bergeser

Contoh: jumlah terbesar dari 3 angka berurutan.

```csharp
int[] x = { 2, 1, 4, 3, 1 };
int jumlah = x[0] + x[1] + x[2];
int terbesar = jumlah;

for (int i = 3; i < x.Length; i++)
{
    jumlah += x[i] - x[i - 3];     // masukkan yang baru, buang yang lama
    terbesar = Math.Max(terbesar, jumlah);
}
Console.WriteLine(terbesar);       // 8
```

```
[2 1 4] 3 1   = 7
 2 [1 4 3] 1  = 8
 2 1 [4 3 1]  = 8
```

Tidak menghitung ulang dari awal, cukup menambah satu dan mengurangi satu.

## Yang perlu diingat

- Terurut dan mencari pasangan: two pointers.
- Potongan yang berurutan: sliding window.

## Definisi (untuk interview)

- **Two pointers** adalah teknik memakai dua index yang bergerak menurut aturan tertentu untuk menghindari perulangan bersarang.
  - *English:* **Two pointers** is a technique that uses two indexes moving according to a rule, to avoid nested loops.
- **Sliding window** adalah teknik mempertahankan satu rentang elemen berurutan yang digeser sepanjang data, tanpa menghitung ulang dari awal.
  - *English:* **Sliding window** is a technique that maintains a contiguous range of elements and moves it across the data without recalculating from scratch.

---

[Sebelumnya](04-bfs-dan-dfs.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](06-dynamic-programming.md)
