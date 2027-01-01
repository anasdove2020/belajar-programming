# 14.1 Generic

**Generic** membuat satu class atau method bisa dipakai untuk **berbagai tipe**.

## Masalahnya

```csharp
int Pertama(int[] x) { return x[0]; }
string Pertama(string[] x) { return x[0]; }
```

Isinya sama, hanya tipenya yang berbeda. Untuk 10 tipe, kamu menulisnya 10 kali.

## Solusinya

```csharp
Console.WriteLine(Pertama<int>(new[] { 4, 2 }));      // 4
Console.WriteLine(Pertama(new[] { "budi", "ani" }));  // budi

T Pertama<T>(T[] x)
{
    return x[0];
}
```

`T` adalah **tempat untuk tipe**, yang diisi saat dipakai. Pada baris kedua `<string>` tidak ditulis, karena compiler bisa menebaknya.

Itulah arti `List<int>`: sebuah `List` dengan `T` diisi `int`.

## Kenapa tidak memakai `object` saja?

`object` bisa menampung semua tipe, tetapi salah tipe baru ketahuan saat program berjalan. Dengan generic, compiler langsung menolaknya.

## Membatasi T

```csharp
Console.WriteLine(Terbesar(2, 4));     // 4

T Terbesar<T>(T a, T b) where T : IComparable<T>
{
    return a.CompareTo(b) > 0 ? a : b;
}
```

`where` artinya: `T` harus tipe yang bisa dibandingkan.

## Yang perlu diingat

- Satu kode, banyak tipe, tetap diperiksa compiler.

## Definisi (untuk interview)

- **Generic** adalah fitur untuk menulis class atau method dengan tipe sebagai parameter, sehingga bisa dipakai untuk banyak tipe dengan tetap *type-safe*.
  - *English:* **Generics** are a feature for writing classes or methods with types as parameters, so the same code works for many types while staying type-safe.

---

[Sebelumnya](../bab-13-algoritma/06-dynamic-programming.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](02-enum-dan-record.md)
