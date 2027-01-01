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

---

[Sebelumnya](07-abstraction.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](../bab-12-struktur-data/01-big-o.md)
