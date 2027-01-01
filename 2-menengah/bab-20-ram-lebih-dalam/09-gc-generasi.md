# 20.9 Garbage Collector: Generasi

Memeriksa seluruh heap setiap kali itu lambat. Garbage collector memanfaatkan satu kenyataan: **kebanyakan object hanya dipakai sebentar**.

| Generasi&emsp;&emsp; | Isinya&emsp;&emsp; | Diperiksa |
|:---|:---|:---|
| 0 | object baru | sering |
| 1 | selamat satu kali | kadang |
| 2 | sudah lama hidup | jarang |

Object yang masih dipakai saat dibersihkan umumnya naik ke generasi berikutnya.

```csharp
object a = new object();
Console.WriteLine(GC.GetGeneration(a));     // 0

GC.Collect();
Console.WriteLine(GC.GetGeneration(a));     // 1

GC.Collect();
Console.WriteLine(GC.GetGeneration(a));     // 2
```

`GC.Collect()` di sini hanya untuk percobaan. Di program nyata, jangan dipanggil sendiri.

## Tahapnya

1. **Mark:** mulai dari stack dan variable static, ikuti semua address. Yang tercapai ditandai masih dipakai.
2. **Sweep:** yang tidak tercapai menjadi free.
3. **Compact:** object bisa digeser supaya rapat, lalu address di semua variable diperbarui.

Karena itu address object di C# **bisa berubah** selama program berjalan.

## Large Object Heap

Object sebesar **85.000 byte** atau lebih ditaruh di area khusus. Area ini dibersihkan bersama generasi 2, dan biasanya tidak digeser karena menyalinnya mahal.

## Yang perlu diingat

- Object berumur pendek itu murah.
- Yang mahal: banyak object yang hidup cukup lama lalu dibuang.

## Definisi (untuk interview)

- **Generational garbage collection** adalah strategi GC yang mengelompokkan object berdasarkan umurnya, dengan anggapan bahwa kebanyakan object berumur pendek. Di .NET ada generasi 0, 1, dan 2. Object besar ditaruh di *Large Object Heap*.
  - *English:* **Generational garbage collection** is a GC strategy that groups objects by age, based on the observation that most objects die young. .NET has generations 0, 1, and 2. Large objects go to the Large Object Heap.

---

[Sebelumnya](08-fragmentation.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](10-memory-leak.md)
