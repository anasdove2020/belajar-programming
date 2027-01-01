# 25.6 Buffer Overflow, DEP, dan ASLR

> **Ibaratnya:** Formulir dengan kotak untuk 10 huruf. Kalau kamu terus menulis, tulisanmu menimpa kotak di sebelahnya.

**Buffer overflow** terjadi saat program menulis melewati batas tempatnya.

Ini gambaran stack di bahasa yang tidak memeriksa batas, seperti C:

| Area&emsp;&emsp; | Isi sebelumnya&emsp;&emsp; | Setelah menulis terlalu banyak |
|:---|:---|:---|
| 📘 stack | tempat untuk nama | terisi penuh |
| 📘 stack | return address | **ikut tertimpa** |

Return address menentukan CPU kembali ke mana. Kalau tertimpa, program bisa rusak, atau diarahkan ke tempat lain oleh orang jahat.

## Lapisan perlindungan

| Perlindungan&emsp;&emsp; | Caranya |
|:---|:---|
| **Stack canary** | menaruh angka rahasia sebelum return address, lalu memeriksanya sebelum kembali |
| **DEP** (bit NX) | stack dan heap tidak boleh dijalankan sebagai perintah |
| **ASLR** | letak program di memori diacak, jadi sulit ditebak |

Tidak ada satu pun yang sempurna, jadi dipakai bersama-sama.

## Bagaimana dengan C#?

```csharp
int[] x = new int[2];
try
{
    x[2] = 4;
}
catch (IndexOutOfRangeException)
{
    Console.WriteLine("ditolak");     // ditolak
}
```

C# memeriksa setiap index, jadi kesalahan ini dihentikan sebelum merusak memori. Pengecualiannya kalau kamu memakai `unsafe` atau memanggil library dari C.

## Yang perlu diingat

- Melewati batas bisa menimpa return address.
- C# menjaganya dengan memeriksa index.

## Definisi (untuk interview)

- **Buffer overflow** adalah kesalahan ketika program menulis melewati batas buffer dan menimpa memori di sebelahnya.
  - *English:* A **buffer overflow** is a bug in which a program writes past the end of a buffer and overwrites adjacent memory.
- **DEP** (*Data Execution Prevention*) adalah perlindungan yang mencegah area data dijalankan sebagai kode.
  - *English:* **DEP** (Data Execution Prevention) is a protection that prevents data regions from being executed as code.
- **ASLR** (*Address Space Layout Randomization*) adalah pengacakan letak area memori program supaya address-nya sulit ditebak.
  - *English:* **ASLR** (Address Space Layout Randomization) randomizes where a program's memory regions are placed, so addresses are hard to guess.

---

[Sebelumnya](05-ecc-dan-rowhammer.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](07-boxing.md)
