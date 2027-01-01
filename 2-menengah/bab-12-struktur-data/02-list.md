# 12.2 List

Array ukurannya tetap. **`List`** bisa bertambah.

```csharp
List<int> angka = new List<int>();
angka.Add(1);
angka.Add(2);
angka.Add(4);

Console.WriteLine(angka[2]);        // 4
Console.WriteLine(angka.Count);     // 3

angka.Remove(2);
Console.WriteLine(string.Join(" ", angka));   // 1 4
```

`List<int>` dibaca "list berisi int". Jumlah isinya memakai `Count`, bukan `Length`.

## Cara kerjanya

Di dalam `List` ada **array biasa** yang sengaja dibuat lebih besar.

```
isi      : [ 1 | 2 | 4 | _ ]     Count = 3, tempatnya = 4
Add(3)   : [ 1 | 2 | 4 | 3 ]     masih muat
Add(1)   : penuh!
           buat array baru 2x lebih besar, salin semua, lalu tambahkan
           [ 1 | 2 | 4 | 3 | 1 | _ | _ | _ ]
```

Array lama dibersihkan garbage collector. Ini cara yang sama dengan `x = new int[]` yang sudah kamu pelajari.

## Kecepatannya

| Yang dilakukan&emsp;&emsp; | Big O&emsp;&emsp; | Kenapa |
|:---|:---|:---|
| `angka[i]` | O(1) | address dihitung |
| `Add` | rata-rata O(1) | menyalin hanya sesekali |
| `Insert(0, ...)` | O(n) | semua isi harus digeser |
| `Contains` | O(n) | diperiksa satu per satu |

## Yang perlu diingat

- Jumlah pasti: array. Jumlah berubah: `List`.
- Kalau jumlahnya bisa diperkirakan, `new List<int>(1000)` mengurangi penyalinan.

## Definisi (untuk interview)

- **List** (*dynamic array*) adalah struktur data berbasis array yang ukurannya bisa bertambah otomatis. Akses index O(1), menambah di akhir O(1) secara *amortized*, dan menyisipkan di tengah O(n).
  - *English:* A **list** (dynamic array) is an array-based data structure that grows automatically. Index access is O(1), adding at the end is amortized O(1), and inserting in the middle is O(n).

---

[Sebelumnya](01-big-o.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](03-linked-list.md)
