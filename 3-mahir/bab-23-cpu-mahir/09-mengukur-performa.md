# 23.9 Mengukur Performa

Jangan menebak bagian mana yang lambat. **Ukur.**

## Cara sederhana

```csharp
var jam = System.Diagnostics.Stopwatch.StartNew();
Kerjakan();
Console.WriteLine($"{jam.ElapsedMilliseconds} ms");
```

Cukup untuk gambaran kasar. Tetapi hasilnya berubah-ubah, karena ada JIT, cache, garbage collector, dan program lain.

## Benchmark: membandingkan dua cara

Pakai paket **BenchmarkDotNet**. Kodenya dijalankan berkali-kali, lalu dihitung rata-ratanya.

```csharp
[MemoryDiagnoser]
public class Uji
{
    [Benchmark]
    public string Sambung()
    {
        string s = "";
        for (int i = 0; i < 1000; i++) s += "a";
        return s;
    }

    [Benchmark]
    public string Builder()
    {
        var sb = new System.Text.StringBuilder();
        for (int i = 0; i < 1000; i++) sb.Append('a');
        return sb.ToString();
    }
}
```

Jalankan dalam mode **Release**: `dotnet run -c Release`. Mode Debug tidak dioptimalkan, jadi hasilnya menyesatkan.

## Profiler: mencari bagian yang lambat

Profiler menunjukkan method mana yang memakan waktu atau memori paling banyak. Visual Studio punya, dan ada juga `dotnet-trace` dan `dotnet-counters`.

## Urutan yang benar

1. Pastikan program benar dulu.
2. Ukur dengan profiler dan temukan bagian terlambat.
3. Perbaiki **satu** hal.
4. Ukur lagi. Kalau tidak membaik, kembalikan.

## Yang perlu diingat

- Mengganti O(n²) menjadi O(n) biasanya jauh lebih berarti daripada menghemat detail kecil.

## Definisi (untuk interview)

- **Benchmark** adalah pengukuran kecepatan yang terkendali dan bisa diulang untuk membandingkan kode.
  - *English:* A **benchmark** is a controlled, repeatable performance measurement used to compare code.
- **Profiling** adalah menganalisis program yang berjalan untuk menemukan bagian yang paling banyak memakai waktu atau memori.
  - *English:* **Profiling** is analyzing a running program to find the parts that use the most time or memory.

---

[Sebelumnya](08-spectre-dan-meltdown.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](../bab-24-kode-mesin-dan-compiler-mahir/01-susunan-bit-perintah.md)
