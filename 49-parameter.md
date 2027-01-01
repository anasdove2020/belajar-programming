# 49. Parameter

**Parameter** membuat satu method bisa dipakai untuk data yang berbeda.

```csharp
Sapa("Budi");
Sapa("Ani");

void Sapa(string nama)
{
    Console.WriteLine($"Halo, {nama}");
}
```

| Istilah&emsp;&emsp; | Artinya&emsp;&emsp; | Contoh |
|:---|:---|:---|
| Parameter | variable yang disiapkan method | `string nama` |
| Argument | nilai yang dikirim | `"Budi"` |

## Lebih dari satu

```csharp
Tambah(2, 3);

void Tambah(int a, int b)
{
    Console.WriteLine(a + b);     // 5
}
```

Urutannya harus sama: 2 masuk ke `a`, 3 masuk ke `b`.

## Nilai bawaan

```csharp
Sapa();              // Halo, tamu
Sapa("Budi");        // Halo, Budi

void Sapa(string nama = "tamu")
{
    Console.WriteLine($"Halo, {nama}");
}
```

## Yang perlu diingat

- Parameter adalah variable milik method, letaknya di stack atau register.
- Isinya salinan dari yang dikirim. Lihat [Method dan memori](33-method-dan-memori.md).

---

[Sebelumnya](48-method.md) | [Daftar isi](daftar-isi.md) | [Berikutnya](50-return.md)
