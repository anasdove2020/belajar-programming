# 11.7 Abstraction

**Abstraction** artinya memakai sesuatu tanpa perlu tahu cara kerjanya. Seperti menyetir: cukup tahu setir dan rem, tidak perlu tahu isi mesin.

## Interface: daftar kemampuan

```csharp
Kirim(new Email());       // Email: Halo
Kirim(new Sms());         // SMS: Halo

void Kirim(IPengirim p)
{
    p.KirimPesan("Halo");
}

interface IPengirim
{
    void KirimPesan(string isi);
}

class Email : IPengirim
{
    public void KirimPesan(string isi) => Console.WriteLine($"Email: {isi}");
}

class Sms : IPengirim
{
    public void KirimPesan(string isi) => Console.WriteLine($"SMS: {isi}");
}
```

`IPengirim` hanya berkata "harus bisa `KirimPesan`". Caranya terserah masing-masing class. Method `Kirim` tidak peduli yang dipakai email atau SMS.

(`=>` adalah bentuk singkat untuk method yang isinya satu baris.)

## Abstract class: setengah jadi

Abstract class boleh punya field dan method yang sudah jadi, tetapi tidak bisa dibuat dengan `new`. Turunannya wajib melengkapi bagian yang `abstract`.

|&emsp;&emsp; | Interface&emsp;&emsp; | Abstract class |
|:---|:---|:---|
| Artinya | "bisa melakukan" | "adalah sejenis" |
| Punya field | tidak | ya |
| Jumlah yang bisa dipakai | banyak | satu |

## Yang perlu diingat

- Bergantunglah pada kemampuan, bukan pada class tertentu.
- Kalau ragu, pakai interface.

## Definisi (untuk interview)

- **Abstraction** adalah prinsip OOP yang menampilkan hal penting dan menyembunyikan detail pelaksanaannya.
  - *English:* **Abstraction** is an OOP principle that exposes what matters and hides the implementation details.
- **Interface** adalah kontrak yang menyatakan anggota apa yang harus disediakan sebuah tipe.
  - *English:* An **interface** is a contract that states which members a type must provide.
- **Abstract class** adalah class yang tidak bisa dibuat object-nya langsung, dan boleh berisi field serta method yang sudah jadi maupun yang belum.
  - *English:* An **abstract class** is a class that cannot be instantiated directly and may contain fields and both implemented and unimplemented methods.

---

[Sebelumnya](06-polymorphism.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](08-composition.md)
