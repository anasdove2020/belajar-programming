# 15.2 JSON

**JSON** adalah tulisan dengan aturan tertentu, untuk menyimpan atau mengirim data.

```json
{
  "nama": "Budi",
  "umur": 20,
  "hobi": ["baca", "lari"]
}
```

| Tanda&emsp;&emsp; | Artinya |
|:---|:---|
| `{ }` | object |
| `[ ]` | array |
| `"nama": "Budi"` | nama dan isinya |

## Kenapa perlu?

Object di RAM berisi address, dan address itu tidak ada artinya di komputer lain. Jadi isinya harus diubah menjadi tulisan yang bisa dimengerti semua program.

- Object menjadi tulisan: **serialize**
- Tulisan menjadi object: **deserialize**

```csharp
using System.Text.Json;

var s = new Siswa("Budi", 20);

string json = JsonSerializer.Serialize(s);
Console.WriteLine(json);              // {"Nama":"Budi","Umur":20}

Siswa? t = JsonSerializer.Deserialize<Siswa>(json);
Console.WriteLine(t!.Nama);           // Budi

record Siswa(string Nama, int Umur);
```

## Yang perlu diingat

- `t` adalah object **baru**, bukan object `s`.
- Secara bawaan huruf besar dan kecil dibedakan: `nama` tidak cocok dengan `Nama`.

---

[Sebelumnya](01-file.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](03-database-dan-sql.md)
