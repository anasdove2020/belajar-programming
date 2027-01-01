# 34. Stack Overflow

**Stack overflow** terjadi kalau stack penuh.

## Kenapa bisa penuh?

Setiap method yang dipanggil memakai tempat di stack, dan baru dilepas saat method itu selesai. Kalau method terus memanggil method lain tanpa pernah selesai, stack terus bertambah.

```csharp
void Ulang()
{
    int n = 1;
    Ulang();      // memanggil dirinya sendiri, tanpa henti
}
```

```
Ulang ke-1  ->  n
Ulang ke-2  ->  n
Ulang ke-3  ->  n
...              stack terus maju, tidak pernah mundur
PENUH            program dihentikan
```

Stack di Windows biasanya hanya 1 MB, jadi cepat habis.

## Bedanya dengan heap penuh

| Masalah&emsp;&emsp; | Penyebab yang umum&emsp;&emsp; | Error |
|:---|:---|:---|
| Stack penuh | method memanggil dirinya tanpa henti | `StackOverflowException` |
| Heap penuh | data terlalu banyak | `OutOfMemoryException` |

Stack overflow **tidak bisa ditangkap** dengan `try` dan `catch`. Program langsung mati.

## Yang perlu diingat

- Stack kecil, dan hanya mundur saat method selesai.
- Penyebab paling umum: method yang memanggil dirinya tanpa titik berhenti.

---

[Sebelumnya](33-method-dan-memori.md) | [Daftar isi](daftar-isi.md) | [Berikutnya](35-struct.md)
