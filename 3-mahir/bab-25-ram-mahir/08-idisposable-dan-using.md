# 25.8 IDisposable dan Using

Garbage collector hanya mengurus **memori**. File, koneksi database, dan koneksi jaringan harus ditutup sendiri.

`IDisposable` adalah interface dengan satu method, `Dispose()`, yang artinya "aku sudah selesai, tutup".

```csharp
using (var a = new Alat())
{
    Console.WriteLine("dipakai");
}
Console.WriteLine("lanjut");

class Alat : IDisposable
{
    public void Dispose()
    {
        Console.WriteLine("ditutup");
    }
}
```

Yang tampil: `dipakai`, `ditutup`, `lanjut`.

`using` memanggil `Dispose()` **walaupun terjadi error** di dalamnya. Sama seperti `try` dan `finally`.

## Bentuk singkat

```csharp
using var f = new StreamReader("catatan.txt");
// ditutup otomatis di akhir blok
```

## Kenapa tidak menunggu garbage collector?

Waktunya tidak pasti. Selama belum ditutup, file bisa tetap terkunci dan program lain tidak bisa memakainya.

## Yang perlu diingat

- Kalau sebuah class punya `Dispose()`, umumnya pakai `using`.
- Pengecualian yang terkenal: `HttpClient` sebaiknya dipakai ulang, bukan dibuat dan ditutup terus-menerus.
- `Dispose()` tidak menghapus object dari heap. Itu tetap tugas garbage collector.

## Definisi (untuk interview)

- **Unmanaged resource** adalah resource di luar kendali garbage collector, misalnya file handle dan koneksi jaringan.
  - *English:* An **unmanaged resource** is a resource outside the garbage collector's control, such as a file handle or a network connection.
- **IDisposable** adalah interface .NET dengan method `Dispose()` untuk melepas resource secara pasti. **using** memastikan `Dispose()` dipanggil, juga saat terjadi exception.
  - *English:* **IDisposable** is a .NET interface whose `Dispose()` method releases resources deterministically. **using** ensures that `Dispose()` is called, even if an exception occurs.

---

[Sebelumnya](07-boxing.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](09-span.md)
