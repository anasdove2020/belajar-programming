# 8.8 Mengolah Tulisan

> **Ibaratnya:** Seperti memakai gunting dan lem pada kertas bertulisan. Hasilnya selalu kertas baru.

String punya banyak perintah bawaan:

```csharp
string s = "Halo Budi";

Console.WriteLine(s.Length);               // 9
Console.WriteLine(s.ToUpper());            // HALO BUDI
Console.WriteLine(s.Contains("Budi"));     // True
Console.WriteLine(s.IndexOf("Budi"));      // 5
Console.WriteLine(s.Substring(5, 4));      // Budi
Console.WriteLine(s.Replace("Budi", "Ani"));   // Halo Ani
Console.WriteLine(s);                      // tetap Halo Budi
```

Perhatikan baris terakhir. String **immutable**, jadi semua perintah itu membuat string **baru**. Kalau ingin menyimpannya, tampung hasilnya:

```csharp
s = s.Replace("Budi", "Ani");
```

## Memecah dan menggabungkan

```csharp
string[] nama = "budi,ani,choirul".Split(',');
Console.WriteLine(nama.Length);                 // 3
Console.WriteLine(string.Join(" - ", nama));    // budi - ani - choirul
```

## Menggabungkan banyak potongan

Memakai `+` di dalam perulangan panjang membuat string baru di setiap putaran. Untuk itu ada `StringBuilder`:

```csharp
var teks = new System.Text.StringBuilder();
for (int i = 0; i < 3; i++)
{
    teks.Append(i);
}
Console.WriteLine(teks.ToString());     // 012
```

## Yang perlu diingat

- Perintah string tidak mengubah aslinya, tetapi mengembalikan yang baru.
- Pakai `StringBuilder` kalau menggabungkan sangat banyak potongan.

## Definisi (untuk interview)

- **String manipulation** adalah pengolahan teks, misalnya memotong, menggabung, mencari, atau mengganti.
  - *English:* **String manipulation** is the processing of text, such as splitting, joining, searching, or replacing.
- **StringBuilder** adalah class .NET untuk menyusun teks secara mutable, sehingga tidak membuat string baru di setiap perubahan.
  - *English:* **StringBuilder** is a mutable .NET class for building text without creating a new string for every change.

---

[Sebelumnya](07-perulangan-dan-array.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](../bab-09-method/01-method.md)
