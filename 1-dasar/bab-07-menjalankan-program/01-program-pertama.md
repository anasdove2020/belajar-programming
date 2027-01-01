# 7.1 Program Pertama

> **Ibaratnya:** Seperti pertama kali menyalakan kompor dan merebus air. Sederhana, tetapi sekarang kamu benar-benar memasak.

**.NET** adalah alat untuk menerjemahkan dan menjalankan kode C#.

## Memeriksa apakah .NET sudah ada

Buka terminal di VS Code (menu Terminal, New Terminal), lalu ketik:

```
dotnet --version
```

Kalau muncul nomor versi, berarti sudah terpasang. Kalau tidak dikenal, unduh **.NET SDK** dari situs resmi Microsoft.

## Membuat program

```
dotnet new console -o Latihan
cd Latihan
```

| Bagian&emsp;&emsp; | Artinya |
|:---|:---|
| `dotnet new` | buat proyek baru |
| `console` | jenisnya program yang tampil di terminal |
| `-o Latihan` | taruh di folder bernama Latihan |

## Isi foldernya

| File&emsp;&emsp; | Isinya |
|:---|:---|
| `Program.cs` | kode yang kamu tulis |
| `Latihan.csproj` | pengaturan proyek |

## Menjalankannya

Isi `Program.cs`:

```csharp
Console.WriteLine("Halo");
```

Lalu di terminal:

```
dotnet run
```

Di layar muncul `Halo`.

## Yang perlu diingat

- `dotnet new console` membuat program, `dotnet run` menjalankannya.
- Kode ditulis di `Program.cs`.

---

[Sebelumnya](../bab-06-memori-program/17-area-memori-program.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](02-build-dan-run.md)
