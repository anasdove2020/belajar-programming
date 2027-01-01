# 11.4 Encapsulation

**Encapsulation** artinya object menjaga datanya sendiri. Orang luar tidak boleh mengubahnya sembarangan.

## Masalahnya

```csharp
rekening.saldo = -500;      // tidak masuk akal, tetapi boleh
```

## Solusinya: private

```csharp
Rekening r = new Rekening();
r.Setor(100);
Console.WriteLine(r.Tarik(500));     // False, saldo tidak cukup
Console.WriteLine(r.Saldo);          // 100

class Rekening
{
    private decimal saldo;

    public decimal Saldo
    {
        get { return saldo; }
    }

    public void Setor(decimal jumlah)
    {
        saldo += jumlah;
    }

    public bool Tarik(decimal jumlah)
    {
        if (jumlah > saldo)
        {
            return false;
        }
        saldo -= jumlah;
        return true;
    }
}
```

| Kata&emsp;&emsp; | Bisa dipakai dari |
|:---|:---|
| `public` | mana saja |
| `private` | dalam class itu sendiri |
| `protected` | class itu dan turunannya |

`saldo` hanya bisa berubah lewat `Setor` dan `Tarik`, jadi aturannya pasti dijalankan.

## Property

`Saldo` di atas disebut **property**: terlihat seperti field, tetapi sebenarnya method. Bentuk singkatnya:

```csharp
public string Nama { get; set; }            // boleh dibaca dan diubah
public decimal Saldo { get; private set; }  // diubah hanya dari dalam
```

## Yang perlu diingat

- Mulai dari `private`. Buka hanya yang memang perlu.
- Private adalah aturan compiler, bukan penguncian di RAM.

## Definisi (untuk interview)

- **Encapsulation** adalah prinsip OOP yang menyatukan data dan perilaku dalam satu unit, serta membatasi akses langsung ke data di dalamnya.
  - *English:* **Encapsulation** is an OOP principle that bundles data and behavior into one unit and restricts direct access to its internal data.
- **Access modifier** adalah kata kunci yang menentukan siapa yang boleh mengakses sebuah anggota, misalnya `public`, `private`, dan `protected`.
  - *English:* An **access modifier** is a keyword that controls who can access a member, such as `public`, `private`, and `protected`.

---

[Sebelumnya](03-static.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](05-inheritance.md)
