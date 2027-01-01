# 11.6 Polymorphism

**Polymorphism** artinya satu perintah, perilakunya berbeda tergantung object-nya.

```csharp
Hewan[] daftar = { new Kucing(), new Anjing() };

foreach (Hewan h in daftar)
{
    h.Bersuara();
}

class Hewan
{
    public virtual void Bersuara()
    {
        Console.WriteLine("...");
    }
}

class Kucing : Hewan
{
    public override void Bersuara()
    {
        Console.WriteLine("Meong");
    }
}

class Anjing : Hewan
{
    public override void Bersuara()
    {
        Console.WriteLine("Guk");
    }
}
```

Hasilnya `Meong`, lalu `Guk`.

| Kata&emsp;&emsp; | Artinya |
|:---|:---|
| `virtual` | method ini boleh diganti oleh turunannya |
| `override` | ini penggantinya |

## Dari mana komputer tahu method yang mana?

Dari **penanda tipe** di depan setiap object di heap. Penanda itu menunjuk ke daftar method milik tipe tersebut. Saat `h.Bersuara()` dipanggil, CPU melihat penanda itu dulu, lalu melompat ke method yang tepat.

## Apa gunanya?

Menambah hewan baru cukup dengan membuat class baru. Perulangan di atas **tidak perlu diubah**. Tanpa polymorphism, kita harus menulis `if` untuk setiap jenis hewan.

## Yang perlu diingat

- Tipe variable menentukan apa yang **boleh dipanggil**.
- Tipe object menentukan apa yang **dijalankan**.

## Definisi (untuk interview)

- **Polymorphism** adalah prinsip OOP yang memungkinkan object dari tipe berbeda dipakai lewat tipe yang sama, dengan perilakunya masing-masing.
  - *English:* **Polymorphism** is an OOP principle that lets objects of different types be used through the same type, each with its own behavior.
- **Overriding** adalah mengganti isi method `virtual` atau `abstract` di class turunan (ditentukan saat program berjalan). **Overloading** adalah beberapa method bernama sama dengan parameter berbeda (ditentukan saat kompilasi).
  - *English:* **Overriding** replaces a `virtual` or `abstract` method in a derived class (resolved at run time). **Overloading** is having several methods with the same name but different parameters (resolved at compile time).

---

[Sebelumnya](05-inheritance.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](07-abstraction.md)
