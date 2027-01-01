# 25.9 Span

`Substring` membuat string baru di heap. **`Span<T>`** menunjuk ke sebagian data yang **sudah ada**, tanpa menyalin.

```csharp
int[] x = { 1, 2, 3, 4 };
Span<int> tengah = x.AsSpan(1, 2);     // mulai index 1, sebanyak 2

tengah[0] = 9;
Console.WriteLine(x[1]);               // 9, array aslinya ikut berubah
```

Isinya hanya dua hal: **address awal** dan **panjang**.

```
tengah: address x[1], panjang 2
             |
        [ 1 | 2 | 3 | 4 ]
```

## Untuk string

```csharp
string tanggal = "2026-12-31";
ReadOnlySpan<char> tahun = tanggal.AsSpan(0, 4);
Console.WriteLine(int.Parse(tahun));   // 2026
```

Tidak ada string baru yang dibuat. Namanya `ReadOnlySpan`, karena isi string tidak boleh diubah.

## Batasannya

`Span` hanya boleh berada di stack. Jadi tidak bisa menjadi field class biasa, dan tidak bisa dipakai melewati `await`. Untuk itu ada `Memory<T>`.

## Cara lain mengurangi allocation

- `StringBuilder` untuk menyambung string di dalam perulangan.
- Memberi ukuran awal pada `List`.
- Memakai ulang array dengan `ArrayPool`.

## Yang perlu diingat

- Hanya perlu di bagian yang terbukti lambat, setelah [diukur](../bab-23-cpu-mahir/09-mengukur-performa.md).

## Definisi (untuk interview)

- **Span\<T>** adalah tipe .NET yang mewakili sepotong memori berurutan secara type-safe, tanpa menyalin datanya. Span adalah `ref struct`, sehingga tidak bisa disimpan di heap.
  - *English:* **Span\<T>** is a .NET type that represents a contiguous region of memory in a type-safe way, without copying the data. It is a `ref struct`, so it cannot be stored on the heap.

---

[Sebelumnya](08-idisposable-dan-using.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](../bab-26-sistem-operasi-mahir/01-scheduler-lebih-dalam.md)
