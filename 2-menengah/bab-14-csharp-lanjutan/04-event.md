# 14.4 Event

**Event** adalah pemberitahuan: "sesuatu terjadi, siapa pun yang mendaftar akan dipanggil".

```csharp
var t = new Tombol();
t.Diklik += () => Console.WriteLine("Simpan data");
t.Diklik += () => Console.WriteLine("Bunyikan suara");

t.Klik();

class Tombol
{
    public event Action? Diklik;

    public void Klik()
    {
        Diklik?.Invoke();
    }
}
```

Yang tampil: `Simpan data`, lalu `Bunyikan suara`.

| Bagian&emsp;&emsp; | Artinya |
|:---|:---|
| `event Action? Diklik` | daftar method yang akan dipanggil |
| `+=` | mendaftar |
| `-=` | berhenti mendaftar |
| `?.Invoke()` | panggil semua, kalau ada yang mendaftar |

## Kenapa perlu?

`Tombol` tidak perlu tahu siapa yang memakainya. Fungsi baru bisa ditambahkan tanpa mengubah class `Tombol`.

## Hati-hati memori

Event menyimpan address object yang mendaftar. Selama event masih hidup, object itu **tidak dibersihkan** garbage collector. Kalau sudah tidak perlu, lepas dengan `-=`.

## Yang perlu diingat

- Event = daftar delegate yang hanya bisa dipanggil dari dalam class-nya.

## Definisi (untuk interview)

- **Event** adalah mekanisme bagi sebuah object untuk memberi tahu object lain bahwa sesuatu terjadi. Di C#, event dibangun di atas delegate dan mengikuti pola publisher-subscriber.
  - *English:* An **event** is a mechanism that lets an object notify other objects that something has happened. In C#, events are built on delegates and follow the publisher-subscriber pattern.

---

[Sebelumnya](03-delegate-dan-lambda.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](05-linq.md)
