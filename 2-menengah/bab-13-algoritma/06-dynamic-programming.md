# 13.6 Dynamic Programming

**Dynamic programming** artinya: simpan hasil yang sudah dihitung, supaya tidak dihitung lagi.

## Masalahnya

Fibonacci: setiap angka adalah jumlah dua angka sebelumnya. 0, 1, 1, 2, 3, 5, 8...

```csharp
int Fib(int n)
{
    if (n <= 1) return n;
    return Fib(n - 1) + Fib(n - 2);
}
```

`Fib(5)` menghitung `Fib(3)` dua kali dan `Fib(2)` tiga kali. Untuk `Fib(50)`, ada miliaran panggilan.

## Cara 1: ingat hasilnya

```csharp
var ingat = new Dictionary<int, long>();
Console.WriteLine(Fib(50));          // 12586269025

long Fib(int n)
{
    if (n <= 1) return n;
    if (ingat.TryGetValue(n, out long ada)) return ada;

    long hasil = Fib(n - 1) + Fib(n - 2);
    ingat[n] = hasil;
    return hasil;
}
```

## Cara 2: susun dari bawah

```csharp
long a = 0, b = 1;
for (int i = 0; i < 50; i++)
{
    (a, b) = (b, a + b);
}
Console.WriteLine(a);                // 12586269025
```

Keduanya O(n).

## Kapan bisa dipakai?

1. Masalahnya bisa dipecah menjadi masalah yang lebih kecil.
2. Masalah kecil yang **sama** muncul berkali-kali.

## Yang perlu diingat

- Mulai dari recursion biasa, lalu tambahkan ingatan.

## Definisi (untuk interview)

- **Dynamic programming** adalah teknik menyelesaikan masalah dengan memecahnya menjadi submasalah yang berulang, lalu menyimpan hasilnya agar tidak dihitung lagi.
  - *English:* **Dynamic programming** is a technique that solves a problem by breaking it into overlapping subproblems and storing their results to avoid recomputation.
- **Memoization** adalah menyimpan hasil pemanggilan (*top-down*). **Tabulation** adalah mengisi tabel dari submasalah terkecil (*bottom-up*).
  - *English:* **Memoization** caches the results of calls (top-down). **Tabulation** fills a table starting from the smallest subproblems (bottom-up).

---

[Sebelumnya](05-two-pointers-dan-sliding-window.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](../bab-14-csharp-lanjutan/01-generic.md)
