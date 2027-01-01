# 9.6 Recursion

> **Ibaratnya:** Seperti boneka Rusia: dibuka, ada yang lebih kecil di dalamnya, sampai yang terkecil.

**Recursion** memecah masalah menjadi masalah yang sama, tetapi lebih kecil.

Contoh faktorial: 4! = 4 x 3 x 2 x 1. Bisa juga ditulis 4! = 4 x 3!

```csharp
Console.WriteLine(Faktorial(4));     // 24

int Faktorial(int n)
{
    if (n <= 1)
    {
        return 1;                    // titik berhenti
    }
    return n * Faktorial(n - 1);     // masalah yang lebih kecil
}
```

## Yang terjadi

```
Faktorial(4)  =  4 * Faktorial(3)
                     3 * Faktorial(2)
                         2 * Faktorial(1)
                             1
                         2 * 1  = 2
                     3 * 2      = 6
                 4 * 6          = 24
```

Setiap panggilan punya `n` sendiri di stack. Panggilan pertama baru selesai setelah semua yang di dalamnya selesai.

## Dua syarat wajib

1. Ada **titik berhenti**.
2. Setiap panggilan harus **mendekati** titik berhenti itu.

Kalau tidak, terjadi [stack overflow](../bab-06-memori-program/15-stack-overflow.md).

## Yang perlu diingat

- Cocok untuk data bertingkat, seperti folder di dalam folder.
- Kalau perulangan biasa sudah cukup jelas, pakai perulangan.

## Definisi (untuk interview)

- **Recursion** adalah teknik ketika sebuah method memanggil dirinya sendiri untuk menyelesaikan versi masalah yang lebih kecil.
  - *English:* **Recursion** is a technique in which a method calls itself to solve a smaller version of the same problem.
- **Base case** adalah kondisi yang menghentikan recursion.
  - *English:* A **base case** is the condition that stops the recursion.

---

[Sebelumnya](05-ref-dan-out.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](../bab-10-mencari-kesalahan/01-jenis-kesalahan.md)
