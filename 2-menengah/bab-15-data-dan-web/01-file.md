# 15.1 Membaca dan Menulis File

Data di RAM hilang saat program selesai. Supaya tetap ada, simpan ke **file** di disk.

```csharp
File.WriteAllText("catatan.txt", "Halo\nBudi");

string isi = File.ReadAllText("catatan.txt");
Console.WriteLine(isi.Length);                       // 9

string[] baris = File.ReadAllLines("catatan.txt");
Console.WriteLine(baris[1]);                         // Budi

File.AppendAllText("catatan.txt", "\nAni");
Console.WriteLine(File.ReadAllLines("catatan.txt").Length);     // 3

File.Delete("catatan.txt");
Console.WriteLine(File.Exists("catatan.txt"));       // False
```

`\n` adalah satu char, yaitu ganti baris.

## Hati-hati

- `WriteAllText` **menimpa** isi lama. Untuk menambah, pakai `AppendAllText`.
- File bisa tidak ada atau sedang dipakai program lain, jadi siapkan `try` dan `catch`.

## File hanyalah byte

Tulisan diubah menjadi byte memakai aturan yang disebut **encoding**. Yang paling umum adalah **UTF-8**: huruf biasa 1 byte, huruf lain 2 sampai 4 byte. Di RAM, `char` C# tetap 2 byte.

## File besar

`ReadAllText` memasukkan semuanya ke RAM. Untuk file besar, baca sebaris demi sebaris:

```csharp
foreach (string b in File.ReadLines("besar.txt"))
{
    Console.WriteLine(b);
}
```

## Yang perlu diingat

- RAM cepat tetapi sementara. Disk lambat tetapi tetap ada.

## Definisi (untuk interview)

- **File I/O** adalah operasi membaca dan menulis data ke file.
  - *English:* **File I/O** is the reading and writing of data to files.
- **Stream** adalah abstraksi untuk membaca atau menulis data secara bertahap, tanpa memuat semuanya ke memori.
  - *English:* A **stream** is an abstraction for reading or writing data gradually, without loading all of it into memory.

---

[Sebelumnya](../bab-14-csharp-lanjutan/06-nullable.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](02-json.md)
