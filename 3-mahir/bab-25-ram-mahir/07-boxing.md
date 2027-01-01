# 25.7 Boxing dan Unboxing

**Boxing** terjadi saat value type dimasukkan ke variable `object`.

```csharp
int a = 1;
object o = a;          // boxing
a = 4;
int b = (int)o;        // unboxing

Console.WriteLine(o);  // 1
Console.WriteLine(b);  // 1
```

## Apa yang terjadi di memori?

Variable `object` hanya bisa menyimpan **address**, sedangkan `a` adalah value langsung di stack. Jadi C# membuat object baru di heap, lalu **menyalin** value-nya ke sana.

```
stack                 heap
a = 4
o = address  ------>  [ info object | 1 ]
b = 1
```

Karena disalin, mengubah `a` tidak mengubah `o`.

## Kenapa perlu dihindari?

Satu `int` yang tadinya 4 byte menjadi object di heap sebesar **24 byte** pada komputer 64 bit, dan harus dibersihkan garbage collector.

## Di mana sering terjadi?

- Koleksi lama seperti `ArrayList`. Gantinya `List<int>`, yang tidak melakukan boxing.
- Value type yang disimpan ke variable interface.

## Unboxing harus tepat

```csharp
object o = 1;
long x = (long)o;      // error: isinya int, bukan long
```

## Yang perlu diingat

- Boxing = membuat object baru di heap dan menyalin.
- Inilah salah satu alasan [generic](../../2-menengah/bab-14-csharp-lanjutan/01-generic.md) dibuat.

## Definisi (untuk interview)

- **Boxing** adalah konversi value type menjadi `object` atau interface, dengan membungkusnya dalam object baru di heap.
  - *English:* **Boxing** is converting a value type to `object` or an interface by wrapping it in a new object on the heap.
- **Unboxing** adalah mengambil kembali value type dari object itu dengan cast eksplisit.
  - *English:* **Unboxing** is extracting the value type from that object with an explicit cast.

---

[Sebelumnya](06-buffer-overflow-dep-aslr.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](08-idisposable-dan-using.md)
