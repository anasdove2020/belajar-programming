# 15.4 C# dengan Database

Program C# dan database adalah dua program yang berbeda. C# mengirim SQL, lalu database mengirim hasilnya.

Contoh dengan **SQLite**, database kecil yang isinya hanya satu file. Pasang dulu paketnya:

```
dotnet add package Microsoft.Data.Sqlite
```

```csharp
using Microsoft.Data.Sqlite;

using var koneksi = new SqliteConnection("Data Source=sekolah.db");
koneksi.Open();

using var cmd = koneksi.CreateCommand();
cmd.CommandText = "SELECT nama FROM siswa WHERE umur > @umur";
cmd.Parameters.AddWithValue("@umur", 21);

using var baca = cmd.ExecuteReader();
while (baca.Read())
{
    Console.WriteLine(baca.GetString(0));
}
```

`using` menutup koneksinya setelah selesai.

## Jangan menyambung tulisan ke SQL

```csharp
// SALAH
cmd.CommandText = "SELECT * FROM siswa WHERE nama = '" + ketikan + "'";
```

Kalau seseorang mengetik `' OR '1'='1`, syaratnya menjadi selalu benar dan semua data keluar. Ini disebut **SQL injection**. Selalu pakai parameter seperti `@umur`.

## ORM

**ORM** seperti Entity Framework Core mengubah baris tabel menjadi object, dan LINQ menjadi SQL:

```csharp
var hasil = db.Siswa.Where(s => s.Umur > 21).ToList();
```

Tetap pelajari SQL dulu, supaya tahu apa yang sebenarnya dikirim.

## Yang perlu diingat

- Buka, pakai, tutup.
- Data dari pengguna selalu lewat parameter.

## Definisi (untuk interview)

- **SQL injection** adalah serangan yang menyisipkan perintah SQL lewat input pengguna.
  - *English:* **SQL injection** is an attack that inserts SQL commands through user input.
- **Parameterized query** adalah query yang memisahkan perintah dari datanya, dan merupakan pencegahan utama SQL injection.
  - *English:* A **parameterized query** keeps the command separate from its data, and is the main defense against SQL injection.
- **ORM** (*Object-Relational Mapper*) adalah alat yang menghubungkan object di kode dengan tabel di database, misalnya Entity Framework Core.
  - *English:* An **ORM** (Object-Relational Mapper) is a tool that maps objects in code to database tables, such as Entity Framework Core.

---

[Sebelumnya](03-database-dan-sql.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](05-http-dan-api.md)
