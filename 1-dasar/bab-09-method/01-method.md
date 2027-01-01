# 9.1 Method

> **Ibaratnya:** Seperti memberi nama "buat teh" untuk lima langkah. Nanti cukup sebut namanya.

**Method** adalah kumpulan perintah yang diberi nama.

```csharp
Sapa();
Sapa();

void Sapa()
{
    Console.WriteLine("Halo");
    Console.WriteLine("Selamat datang");
}
```

Menulis `Sapa();` disebut **memanggil** method. Perintah di dalamnya dijalankan setiap kali dipanggil.

`void` artinya method ini tidak mengembalikan hasil.

## Kenapa kode perlu dipecah?

- **Tidak mengulang.** Tulis sekali, pakai berkali-kali.
- **Mudah diperbaiki.** Kalau salah, cukup diperbaiki di satu tempat.
- **Mudah dibaca.** `HitungRataRata()` lebih jelas daripada 10 baris hitungan.

## Apa yang terjadi di CPU?

1. Address perintah setelah pemanggilan disimpan di stack, supaya tahu harus kembali ke mana.
2. Program counter melompat ke perintah pertama method.
3. Stack pointer maju, untuk variable milik method.
4. Setelah selesai, stack pointer mundur, dan program counter kembali ke address yang disimpan.

## Yang perlu diingat

- Method = perintah yang diberi nama.
- Satu method sebaiknya mengerjakan satu hal.

## Definisi (untuk interview)

- **Method** adalah blok kode bernama yang menjalankan tugas tertentu dan bisa dipanggil berulang kali. Di C#, method selalu menjadi anggota sebuah tipe, misalnya class.
  - *English:* A **method** is a named block of code that performs a specific task and can be called repeatedly. In C#, a method is always a member of a type, such as a class.

---

[Sebelumnya](../bab-08-mengolah-data/08-mengolah-tulisan.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](02-parameter.md)
