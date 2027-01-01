# 12.1 Big O

**Big O** menjelaskan seberapa cepat pekerjaan bertambah saat datanya membesar. Yang diukur bukan detik, tetapi **jumlah langkah**.

| Big O&emsp;&emsp; | Dibaca&emsp;&emsp; | 10 data&emsp;&emsp; | 1.000 data&emsp;&emsp; | 1.000.000 data |
|:---|:---|:---|:---|:---|
| O(1) | tetap | 1 | 1 | 1 |
| O(log n) | dibagi dua terus | 4 | 10 | 20 |
| O(n) | sebanyak data | 10 | 1.000 | 1.000.000 |
| O(n log n) | pengurutan cepat | 40 | 10.000 | 20.000.000 |
| O(n²) | perulangan di dalam perulangan | 100 | 1.000.000 | 1.000.000.000.000 |

Angka untuk log dibulatkan.

## Contoh yang sudah kamu kenal

- `x[1000]` adalah **O(1)**: address-nya dihitung, tidak dicari.
- Mencari angka terbesar di array adalah **O(n)**: semua harus dilihat.

```csharp
for (int i = 0; i < n; i++)          // n kali
{
    for (int j = 0; j < n; j++)      // masing-masing n kali
    {
        // total n x n, jadi O(n²)
    }
}
```

## Kenapa detail kecil diabaikan?

O(2n) ditulis O(n). Yang penting adalah **bentuk pertumbuhannya**. Untuk data yang sangat besar, O(n) pasti mengalahkan O(n²), walaupun setiap langkahnya lebih lambat.

## Yang perlu diingat

- Untuk data kecil, Big O jarang terasa.
- Curigai perulangan di dalam perulangan kalau datanya banyak.

## Definisi (untuk interview)

- **Big O notation** adalah notasi yang menyatakan batas atas pertumbuhan waktu atau memori sebuah algoritma terhadap ukuran input, dengan mengabaikan konstanta.
  - *English:* **Big O notation** describes an upper bound on how an algorithm's time or memory grows with input size, ignoring constant factors.
- **Time complexity** mengukur pertumbuhan jumlah langkah. **Space complexity** mengukur pertumbuhan pemakaian memori.
  - *English:* **Time complexity** measures how the number of steps grows. **Space complexity** measures how memory usage grows.

---

[Sebelumnya](../bab-11-oop/08-composition.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](02-list.md)
