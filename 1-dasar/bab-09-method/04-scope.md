# 9.4 Scope

> **Ibaratnya:** Seperti spidol milik satu kelas: hanya bisa dipakai di kelas itu.

**Scope** adalah bagian kode tempat sebuah variable bisa dipakai. Biasanya dibatasi oleh `{ }`.

```csharp
if (true)
{
    int a = 1;
    Console.WriteLine(a);     // boleh
}
Console.WriteLine(a);         // error: a tidak dikenal di sini
```

Aturannya: variable bisa dipakai di dalam `{ }` tempat ia dibuat, termasuk `{ }` yang lebih dalam.

```csharp
int total = 0;

for (int i = 0; i < 3; i++)
{
    total += i;               // boleh, total dibuat di luar
}

Console.WriteLine(total);     // 3
```

`i` hanya ada di dalam perulangan. `total` dibuat di luar supaya masih bisa dipakai setelahnya.

## Kenapa dibatasi?

- Nama yang sama bisa dipakai di method lain tanpa bentrok.
- Lebih mudah mencari siapa yang mengubah sebuah variable.
- Tempatnya di stack bisa dilepas saat method selesai.

## Yang perlu diingat

- Buat variable sedekat mungkin dengan tempat memakainya.
- Kalau hasilnya dibutuhkan setelah `{ }`, buat variable-nya di luar.

## Definisi (untuk interview)

- **Scope** adalah bagian kode tempat sebuah nama, misalnya variable, bisa dipakai.
  - *English:* **Scope** is the part of the code where a name, such as a variable, can be used.
- **Local variable** adalah variable yang dideklarasikan di dalam method atau blok, dan hanya bisa dipakai di sana.
  - *English:* A **local variable** is a variable declared inside a method or block, and it can only be used there.

---

[Sebelumnya](03-return.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](05-ref-dan-out.md)
