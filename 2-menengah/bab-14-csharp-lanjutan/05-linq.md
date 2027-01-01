# 14.5 LINQ

**LINQ** mengolah kumpulan data dengan kalimat pendek.

```csharp
int[] x = { 4, 1, 3, 2 };

var hasil = x.Where(n => n > 1)
             .OrderBy(n => n)
             .Select(n => n * 10);

Console.WriteLine(string.Join(" ", hasil));     // 20 30 40
```

| Tahap&emsp;&emsp; | Isinya |
|:---|:---|
| awal | 4 1 3 2 |
| `Where(n => n > 1)` | 4 3 2 |
| `OrderBy(n => n)` | 2 3 4 |
| `Select(n => n * 10)` | 20 30 40 |

## Yang sering dipakai

| Method&emsp;&emsp; | Gunanya |
|:---|:---|
| `Where` | menyaring |
| `Select` | mengubah setiap data |
| `OrderBy` | mengurutkan |
| `First`, `FirstOrDefault` | mengambil yang pertama |
| `Any`, `All` | ada yang cocok? semua cocok? |
| `Count`, `Sum`, `Max` | menghitung |
| `GroupBy` | mengelompokkan |
| `ToList`, `ToArray` | menyimpan hasilnya |

## Hati-hati: LINQ menunda pekerjaan

```csharp
var angka = new List<int> { 1, 2 };
var besar = angka.Where(n => n > 1);
angka.Add(4);

Console.WriteLine(besar.Count());     // 2, bukan 1
```

`Where` belum menyaring apa pun saat ditulis. Penyaringan terjadi saat hasilnya **dipakai**, jadi 4 ikut terhitung. Pakai `ToList()` kalau ingin hasilnya langsung dihitung dan disimpan.

## Yang perlu diingat

- Data aslinya tidak berubah.
- Di dalamnya tetap ada perulangan, jadi tidak gratis.

## Definisi (untuk interview)

- **LINQ** (*Language Integrated Query*) adalah fitur C# untuk menulis query terhadap kumpulan data langsung di dalam bahasa.
  - *English:* **LINQ** (Language Integrated Query) is a C# feature for writing queries over collections of data directly in the language.
- **Deferred execution** adalah perilaku ketika query baru dijalankan saat hasilnya dibaca, bukan saat query ditulis.
  - *English:* **Deferred execution** means a query runs when its results are read, not when it is written.

---

[Sebelumnya](04-event.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](06-nullable.md)
