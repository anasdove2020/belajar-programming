# 11.2 Constructor

**Constructor** adalah method khusus yang berjalan saat `new`.

```csharp
Siswa s = new Siswa("Budi", 20);
Console.WriteLine($"{s.nama}, {s.umur}");     // Budi, 20

class Siswa
{
    public string nama;
    public int umur;

    public Siswa(string nama, int umur)
    {
        this.nama = nama;
        this.umur = umur;
    }
}
```

Cirinya: namanya sama dengan class, dan tidak punya tipe hasil.

## Kenapa butuh constructor?

Tanpa constructor, orang bisa lupa mengisi nama. Dengan constructor, `new Siswa()` tanpa isi ditolak compiler. Object **selalu lengkap** sejak dibuat.

## Yang terjadi saat new

1. Tempat di heap dipesan.
2. Semua field diisi 0 atau `null`.
3. Constructor berjalan dan mengisi field.
4. Address object diberikan ke variable.

## Yang perlu diingat

- Pakai constructor untuk data yang **wajib** ada.
- Kalau tidak menulis constructor, C# menyediakan yang kosong.

## Definisi (untuk interview)

- **Constructor** adalah method khusus yang dijalankan saat object dibuat, untuk menyiapkan keadaan awalnya. Namanya sama dengan class-nya dan tidak punya return type.
  - *English:* A **constructor** is a special method that runs when an object is created, to set up its initial state. It has the same name as the class and no return type.

---

[Sebelumnya](01-method-di-dalam-class.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](03-static.md)
