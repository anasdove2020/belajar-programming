# 11.3 Static

Field biasa: setiap object punya sendiri. Field **`static`**: hanya ada **satu**, dipakai bersama.

```csharp
new Siswa();
new Siswa();
Console.WriteLine(Siswa.jumlah);     // 2

class Siswa
{
    public static int jumlah = 0;

    public Siswa()
    {
        jumlah++;
    }
}
```

Dipanggil lewat nama class, `Siswa.jumlah`, bukan lewat object.

## Method static

Method yang tidak butuh data object:

```csharp
Console.WriteLine(Hitung.Tambah(2, 3));     // 5

static class Hitung
{
    public static int Tambah(int a, int b)
    {
        return a + b;
    }
}
```

`Console.WriteLine` dan `int.Parse` adalah method static.

|&emsp;&emsp; | Biasa&emsp;&emsp; | `static` |
|:---|:---|:---|
| Jumlahnya | satu per object | satu untuk semua |
| Dipanggil lewat | object | nama class |
| Punya `this` | ya | tidak |

## Yang perlu diingat

- Hati-hati dengan field static yang bisa diubah: siapa pun bisa mengubahnya, dan nilainya bertahan selama program jalan.

## Definisi (untuk interview)

- **static** adalah kata kunci yang membuat anggota menjadi milik tipe itu sendiri, bukan milik object tertentu. Field static hanya ada satu dan dipakai bersama.
  - *English:* **static** is a keyword that makes a member belong to the type itself rather than to a specific object. There is only one copy of a static field, and it is shared.

---

[Sebelumnya](02-constructor.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](04-encapsulation.md)
