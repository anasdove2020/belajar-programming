# 27.3 Caching

**Cache** adalah salinan data di tempat yang lebih cepat. Idenya sama dengan [CPU cache](../../2-menengah/bab-18-cpu-lebih-dalam/03-cpu-cache.md).

```
ada di cache?   ya    -->  langsung pakai (cache hit)
                tidak -->  ambil dari database, simpan ke cache (cache miss)
```

```csharp
var cache = new Dictionary<int, string>();
Console.WriteLine(Ambil(1));     // dari database, lalu Budi
Console.WriteLine(Ambil(1));     // langsung Budi

string Ambil(int id)
{
    if (cache.TryGetValue(id, out string? ada)) return ada;

    Console.WriteLine("(ke database)");
    string nama = "Budi";
    cache[id] = nama;
    return nama;
}
```

## Di mana?

| Tempat&emsp;&emsp; | Contoh |
|:---|:---|
| Browser | gambar yang sudah diunduh |
| CDN | salinan file di server yang dekat dengan pengguna |
| Memori server | `IMemoryCache` |
| Server cache bersama | Redis |

## Masalah terbesarnya: data basi

Database sudah berubah, tetapi cache masih berisi yang lama.

1. Beri **batas waktu**, misalnya 5 menit.
2. **Hapus dari cache** saat datanya diubah.

## Kapan cocok?

Data sering dibaca, jarang berubah, dan boleh sedikit terlambat. Contohnya daftar kategori. Jangan untuk saldo rekening.

## Yang perlu diingat

- Cache harus punya batas ukuran. Kalau tidak, memori akan penuh.

## Definisi (untuk interview)

- **Caching** adalah menyimpan salinan data di tempat yang lebih cepat supaya permintaan berikutnya lebih cepat dilayani.
  - *English:* **Caching** is storing a copy of data in a faster place so that later requests are served more quickly.
- **Cache invalidation** adalah membuang atau memperbarui data cache yang sudah tidak sesuai dengan aslinya.
  - *English:* **Cache invalidation** is removing or updating cached data that no longer matches the original.
- **TTL** (*Time To Live*) adalah lama data boleh dipakai sebelum dianggap kedaluwarsa.
  - *English:* **TTL** (Time To Live) is how long data may be used before it is considered expired.

---

[Sebelumnya](02-index-dan-transaction.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](04-keamanan.md)
