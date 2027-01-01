# 11.8 Composition

**Composition** artinya sebuah object **punya** object lain di dalamnya.

```csharp
Mobil m = new Mobil(new Mesin());
m.Jalan();

class Mesin
{
    public void Nyala() => Console.WriteLine("Mesin menyala");
}

class Mobil
{
    private Mesin mesin;

    public Mobil(Mesin mesin)
    {
        this.mesin = mesin;
    }

    public void Jalan()
    {
        mesin.Nyala();
        Console.WriteLine("Mobil jalan");
    }
}
```

## Di memori

Field `mesin` berisi **address** object `Mesin`, sama seperti field `string`:

```
STACK            HEAP (Mobil)             HEAP (Mesin)
m [ addr ] --->  mesin [ addr ] ------->  isi Mesin
```

## Inheritance atau composition?

| Pertanyaan&emsp;&emsp; | Kalau ya |
|:---|:---|
| X **adalah** Y? | inheritance |
| X **punya** Y? | composition |

Composition biasanya lebih luwes. Mesin bisa diganti saat program jalan, sedangkan base class tidak. Mengubah base class juga bisa merusak semua turunannya.

## Yang perlu diingat

- Utamakan composition. Pakai inheritance hanya kalau hubungannya benar-benar "adalah".

## Definisi (untuk interview)

- **Composition** adalah menyusun class dari object lain sebagai bagiannya. Hubungannya disebut *has-a*.
  - *English:* **Composition** is building a class out of other objects as its parts. It models a "has-a" relationship.
- **Composition over inheritance** adalah prinsip yang mengutamakan composition karena lebih fleksibel dan tidak terlalu saling bergantung.
  - *English:* **Composition over inheritance** is a principle that favors composition because it is more flexible and less tightly coupled.

---

[Sebelumnya](07-abstraction.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](../bab-12-struktur-data/01-big-o.md)
