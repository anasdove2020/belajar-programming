# 14.6 Nullable

`int` tidak bisa berisi `null`. Tetapi kadang kita perlu membedakan "nilainya 0" dan "belum diisi".

```csharp
int? umur = null;
Console.WriteLine(umur.HasValue);     // False

umur = 20;
Console.WriteLine(umur.Value);        // 20
```

`int?` dibaca "int yang boleh kosong".

## Di memori

`int?` berisi dua hal: satu `bool` (ada isinya atau tidak) dan satu `int`. Karena **padding**, ukurannya 8 byte, bukan 5.

## Tanda tanya yang membantu

| Tulisan&emsp;&emsp; | Artinya |
|:---|:---|
| `a ?? 0` | kalau `a` null, pakai 0 |
| `a?.Length` | kalau `a` null, hasilnya null, tidak error |
| `a ??= 0` | kalau `a` null, isi dengan 0 |

```csharp
string? nama = null;
Console.WriteLine(nama?.Length ?? 0);     // 0
Console.WriteLine(nama ?? "tamu");        // tamu
```

## Untuk reference type

`string` dari dulu bisa berisi `null`. Tanda `?` pada `string?` hanya **pesan untuk compiler**: "ini memang boleh null". Tanpa `?`, compiler memberi peringatan kalau kamu mengisinya dengan `null`. Di memori tidak ada bedanya.

## Yang perlu diingat

- `int?` benar-benar tipe yang berbeda. `string?` hanya penanda.

## Definisi (untuk interview)

- **Nullable value type** (`int?`) adalah value type yang juga bisa bernilai `null`, diwujudkan dengan `Nullable<T>`.
  - *English:* A **nullable value type** (`int?`) is a value type that can also be `null`, implemented with `Nullable<T>`.
- **Nullable reference type** (`string?`) adalah fitur pemeriksaan compiler yang memberi peringatan tentang kemungkinan `null`, tanpa mengubah tipenya saat program berjalan.
  - *English:* A **nullable reference type** (`string?`) is a compiler feature that warns about possible `null` values without changing the type at run time.

---

[Sebelumnya](05-linq.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](../bab-15-data-dan-web/01-file.md)
