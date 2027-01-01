# 16.6 Design Pattern

**Design pattern** adalah solusi yang sudah punya nama, untuk masalah yang sering muncul. Namanya memudahkan programmer berbicara satu sama lain.

| Pattern&emsp;&emsp; | Masalah yang diselesaikan |
|:---|:---|
| **Strategy** | cara kerjanya bisa diganti-ganti |
| **Factory** | pembuatan object rumit atau perlu dipilih |
| **Observer** | banyak pihak perlu diberi tahu (di C#: event) |
| **Singleton** | hanya boleh ada satu object |
| **Adapter** | dua bagian yang bentuknya tidak cocok |
| **Decorator** | menambah kemampuan tanpa mengubah class |
| **Repository** | memisahkan kode dari cara data disimpan |

## Contoh Strategy

```csharp
var kasir = new Kasir(harga => harga / 2);
Console.WriteLine(kasir.Bayar(100));      // 50

kasir = new Kasir(harga => harga);
Console.WriteLine(kasir.Bayar(100));      // 100

class Kasir(Func<int, int> diskon)
{
    public int Bayar(int harga)
    {
        return diskon(harga);
    }
}
```

Cara menghitung diskon diganti tanpa mengubah `Kasir`.

## Contoh Factory

```csharp
Hewan h = Buat("kucing");
Console.WriteLine(h.Suara());             // Meong

Hewan Buat(string jenis)
{
    return jenis switch
    {
        "kucing" => new Kucing(),
        "anjing" => new Anjing(),
        _ => throw new ArgumentException("Tidak dikenal: " + jenis)
    };
}

abstract class Hewan { public abstract string Suara(); }
class Kucing : Hewan { public override string Suara() { return "Meong"; } }
class Anjing : Hewan { public override string Suara() { return "Guk"; } }
```

## Yang perlu diingat

- Mulai dari masalahnya, bukan dari pattern-nya.
- Memaksakan pattern membuat kode sederhana menjadi rumit.

## Definisi (untuk interview)

- **Design pattern** adalah solusi umum yang bisa dipakai ulang untuk masalah desain software yang sering muncul. Kelompok klasiknya tiga: *creational*, *structural*, dan *behavioral*.
  - *English:* A **design pattern** is a general, reusable solution to a common software design problem. The three classic groups are creational, structural, and behavioral.

---

[Sebelumnya](05-dependency-injection.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](../bab-17-hardware-lebih-dalam/01-transistor.md)
