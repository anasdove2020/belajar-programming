# 15.6 Membuat Web API

Sekarang kita yang menjadi **server**.

```
dotnet new web -o SekolahApi
cd SekolahApi
```

Isi `Program.cs`:

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

var data = new List<Siswa> { new Siswa(1, "Budi") };

app.MapGet("/siswa", () => data);

app.MapGet("/siswa/{id}", (int id) =>
{
    var s = data.FirstOrDefault(x => x.Id == id);
    return s == null ? Results.NotFound() : Results.Ok(s);
});

app.MapPost("/siswa", (Siswa s) =>
{
    data.Add(s);
    return Results.Created($"/siswa/{s.Id}", s);
});

app.Run();

record Siswa(int Id, string Nama);
```

Jalankan dengan `dotnet run`, lalu buka alamat yang tampil di browser, ditambah `/siswa`.

| Permintaan&emsp;&emsp; | Jawaban |
|:---|:---|
| `GET /siswa` | `[{"id":1,"nama":"Budi"}]` |
| `GET /siswa/1` | `{"id":1,"nama":"Budi"}` |
| `GET /siswa/9` | 404 |

`MapGet` menerima lambda: "kalau ada permintaan ini, jalankan method ini".

## Kekurangan contoh ini

- Data hilang saat server mati, karena hanya di RAM. Untuk sungguhan, pakai database.
- `List` tidak aman kalau banyak permintaan datang bersamaan. Lihat [Race condition](../../3-mahir/bab-22-banyak-pekerjaan/03-race-condition.md).

## Yang perlu diingat

- Object otomatis diubah menjadi JSON, dan sebaliknya.

## Definisi (untuk interview)

- **Web API** adalah API yang diakses lewat HTTP.
- **REST** (*Representational State Transfer*) adalah gaya arsitektur yang memandang data sebagai resource dengan URL. Dalam praktiknya, resource diakses memakai method HTTP seperti GET, POST, PUT, dan DELETE.
- **Endpoint** adalah gabungan URL dan method HTTP yang melayani satu operasi.

---

[Sebelumnya](05-http-dan-api.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](../bab-16-kode-yang-baik/01-git.md)
