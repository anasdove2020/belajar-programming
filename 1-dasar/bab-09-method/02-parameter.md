# 9.2 Parameter

> **Ibaratnya:** Seperti memesan teh dan menyebut "gulanya dua".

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
- Isinya salinan dari yang dikirim. Lihat [Method dan memori](../bab-06-memori-program/14-method-dan-memori.md).

## Definisi (untuk interview)

- **Parameter** adalah variable yang dideklarasikan di definisi method untuk menerima data.
  - *English:* A **parameter** is a variable declared in a method definition to receive data.
- **Argument** adalah nilai yang dikirim saat method dipanggil.
  - *English:* An **argument** is the value passed when the method is called.

---

[Sebelumnya](01-method.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](03-return.md)
