# 10.3 Exception

> **Ibaratnya:** Seperti alarm kebakaran. Saat ada masalah, pekerjaan biasa berhenti dan ada yang menanganinya.

**Exception** adalah error saat program jalan. Kalau tidak ditangani, program berhenti.

```csharp
try
{
    int n = int.Parse("abc");
    Console.WriteLine(n);
}
catch (FormatException)
{
    Console.WriteLine("Itu bukan angka");
}
finally
{
    Console.WriteLine("Selesai");
}
```

| Bagian&emsp;&emsp; | Dijalankan |
|:---|:---|
| `try` | kode yang mungkin error |
| `catch` | hanya kalau terjadi error yang cocok |
| `finally` | selalu, ada error atau tidak |

## Yang sering ditemui

| Exception&emsp;&emsp; | Penyebab |
|:---|:---|
| `NullReferenceException` | memakai isi dari `null` |
| `IndexOutOfRangeException` | index melewati batas array |
| `FormatException` | tulisan tidak bisa dijadikan angka |
| `DivideByZeroException` | `int` dibagi 0 |

## Membuat error sendiri

```csharp
try
{
    IsiUmur(-1);
}
catch (ArgumentException e)
{
    Console.WriteLine(e.Message);
}

void IsiUmur(int umur)
{
    if (umur < 0)
    {
        throw new ArgumentException("Umur tidak boleh minus");
    }
}
```

## Yang perlu diingat

- Tangkap hanya error yang bisa kamu tangani.
- Jangan membuat `catch` kosong, karena kesalahannya jadi tersembunyi.
- Kalau bisa dicegah dengan `if`, cegah saja.

## Definisi (untuk interview)

- **Exception** adalah kejadian tidak normal saat program berjalan yang mengganggu alur biasa. Di C#, exception berupa object.
  - *English:* An **exception** is an abnormal event during program execution that disrupts the normal flow. In C#, an exception is an object.
- **Exception handling** adalah mekanisme menangani exception, di C# memakai `try`, `catch`, `finally`, dan `throw`.
  - *English:* **Exception handling** is the mechanism for dealing with exceptions. In C#, it uses `try`, `catch`, `finally`, and `throw`.

---

[Sebelumnya](02-debugger.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](../../2-menengah/bab-11-oop/01-method-di-dalam-class.md)
