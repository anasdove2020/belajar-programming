# 11.1 Method di Dalam Class

Object bisa menyimpan data **dan** melakukan sesuatu dengan data itu.

```csharp
Siswa s = new Siswa { nama = "Budi", nilai = 80 };
Siswa t = new Siswa { nama = "Ani", nilai = 60 };

Console.WriteLine(s.Lulus());     // True
Console.WriteLine(t.Lulus());     // False

class Siswa
{
    public string nama = "";
    public int nilai;

    public bool Lulus()
    {
        return nilai >= 70;
    }
}
```

## Dari mana method tahu nilai milik siapa?

Saat memanggil `s.Lulus()`, address object `s` ikut dikirim diam-diam. Di dalam method, address itu bernama **`this`**.

```
s.Lulus()   ->   Lulus(this = address milik s)
nilai       ->   sama dengan this.nilai
```

## Apakah method disalin ke setiap object?

Tidak. Yang ada di setiap object hanya **field**. Perintah method cukup ada **satu** untuk semua object, karena perintahnya sama. Yang berbeda hanya `this`.

## Kapan this perlu ditulis?

Kalau nama parameter sama dengan nama field:

```csharp
public void IsiNilai(int nilai)
{
    this.nilai = nilai;     // field = parameter
}
```

## Apa itu member?

Semua yang ditulis di dalam class disebut **member** (anggota). Di contoh tadi ada tiga: field `nama`, field `nilai`, dan method `Lulus`.

Jangan tertukar dengan **element**, yaitu isi sebuah array.

## Yang perlu diingat

- Method di dalam class bekerja pada data object itu sendiri.
- `this` = address object yang sedang dipakai.

## Definisi (untuk interview)

- **Instance method** adalah method yang dipanggil lewat sebuah object dan bekerja pada data object itu.
  - *English:* An **instance method** is a method that is called on an object and works with that object's data.
- **this** adalah reference ke object yang sedang menjalankan method tersebut.
  - *English:* **this** is a reference to the object on which the method is currently running.
- **Member** adalah bagian yang dideklarasikan di dalam sebuah tipe, misalnya field, property, method, dan constructor.
  - *English:* A **member** is something declared inside a type, such as a field, property, method, or constructor.

---

[Sebelumnya](../../1-dasar/bab-10-mencari-kesalahan/03-exception.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](02-constructor.md)
