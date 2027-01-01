# 11.5 Inheritance

**Inheritance** artinya sebuah class mewarisi isi class lain.

```csharp
Guru g = new Guru { Nama = "Budi", Mapel = "Fisika" };
g.Sapa();                            // Halo, saya Budi
Console.WriteLine(g.Mapel);          // Fisika

class Orang
{
    public string Nama { get; set; } = "";

    public void Sapa()
    {
        Console.WriteLine($"Halo, saya {Nama}");
    }
}

class Guru : Orang
{
    public string Mapel { get; set; } = "";
}
```

`Guru : Orang` dibaca "Guru adalah Orang". `Guru` otomatis punya `Nama` dan `Sapa`.

| Istilah&emsp;&emsp; | Di contoh |
|:---|:---|
| Base class | `Orang` |
| Derived class | `Guru` |

## Di memori

Object `Guru` hanya **satu** blok di heap. Isinya field dari `Orang`, lalu field dari `Guru`.

## Kapan dipakai?

Hanya kalau kalimat "**X adalah Y**" benar.

- Guru adalah orang: benar.
- Mobil adalah mesin: salah. Mobil **punya** mesin, jadi pakai [composition](08-composition.md).

## Yang perlu diingat

- Satu class C# hanya bisa punya satu base class.
- Jangan memakai inheritance hanya untuk menghemat ketikan.

## Definisi (untuk interview)

- **Inheritance** adalah prinsip OOP yang membuat sebuah class (*derived class*) mewarisi anggota dari class lain (*base class*). Hubungannya disebut *is-a*.
  - *English:* **Inheritance** is an OOP principle in which a class (the derived class) inherits members from another class (the base class). It models an "is-a" relationship.

---

[Sebelumnya](04-encapsulation.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](06-polymorphism.md)
