# 25.4 Memory-Mapped File

> **Ibaratnya:** Daripada memfotokopi seluruh buku, kamu membuka bukunya di meja dan hanya melihat halaman yang perlu.

Biasanya isi file disalin ke array. Dengan **memory-mapped file**, file dipasang ke virtual memory, lalu dibaca **seperti membaca memori**.

```csharp
using System.IO.MemoryMappedFiles;

File.WriteAllBytes("data.bin", new byte[] { 1, 2, 3, 4 });

using (var peta = MemoryMappedFile.CreateFromFile("data.bin"))
using (var isi = peta.CreateViewAccessor())
{
    Console.WriteLine(isi.ReadByte(2));     // 3
    isi.Write(2, (byte)4);                  // langsung mengubah file
}

Console.WriteLine(File.ReadAllBytes("data.bin")[2]);     // 4
File.Delete("data.bin");
```

## Bagaimana bisa?

Memakai **page fault**. Saat bagian yang belum dimuat dibaca, sistem operasi mengambil page itu dari file. Bagian yang tidak disentuh tidak pernah dimuat.

## Kapan berguna?

| Keadaan&emsp;&emsp; | Kenapa |
|:---|:---|
| file sangat besar, dibaca acak | tidak perlu dimuat semua |
| dua process berbagi data | keduanya memasang file yang sama |

Sistem operasi sendiri memakai cara ini untuk memuat `.exe` dan `.dll`.

Kekurangannya, kesalahan disk muncul di tengah kode yang terlihat seperti membaca memori biasa.

## Yang perlu diingat

- File terlihat seperti memori, dan dimuat per page saat disentuh.

## Definisi (untuk interview)

- **Memory-mapped file** adalah file yang dipetakan ke ruang address virtual sebuah process, sehingga bisa dibaca dan ditulis seperti memori biasa.
  - *English:* A **memory-mapped file** is a file mapped into a process's virtual address space, so it can be read and written like ordinary memory.

---

[Sebelumnya](03-numa.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](05-ecc-dan-rowhammer.md)
