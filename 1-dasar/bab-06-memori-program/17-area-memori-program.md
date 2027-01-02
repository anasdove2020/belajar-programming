# 6.17 Area Memori Sebuah Program

> **Ibaratnya:** Satu bangunan dibagi menjadi beberapa ruangan: perpustakaan, papan pengumuman, meja kerja, dan gudang.

Saat program berjalan, memorinya dibagi menjadi beberapa area:

| Area&emsp;&emsp; | Isinya&emsp;&emsp; | Ibaratnya&emsp;&emsp; | Umurnya |
|:---|:---|:---|:---|
| 📕 **kode** | perintah program | buku resep | selama program berjalan |
| 📗 **static** | variable `static` | papan pengumuman | biasanya selama program berjalan |
| 📘 **stack** | tempat untuk variable lokal dan parameter, return address | meja kerja | sampai method selesai |
| 📦 **heap** | object, array, string | gudang | sampai tidak dipakai lagi |

## Apa itu umur?

Umur (*lifetime*) adalah berapa lama sebuah tempat di memori dipakai, sampai akhirnya free lagi.

Seperti kursi di perpustakaan: kamu datang dan mendapat kursi, lalu saat kamu pulang, kursinya boleh dipakai orang lain. Selama duduk, kamu boleh berganti buku. Begitu juga variable: value-nya boleh berganti, tempatnya tetap.

"Selama program berjalan" artinya dari aplikasi dibuka sampai aplikasi tertutup. Setelah itu, sistem operasi mengambil kembali semua areanya.

## Contoh

```csharp
Hitung.Mulai();

class Hitung
{
    static int jumlah = 1;

    public static void Mulai()
    {
        int a = 2;
        int[] x = new int[] { 3, 4 };
        Console.WriteLine(jumlah + a + x[0]);     // 6
    }
}
```

| Yang mana&emsp;&emsp; | Ada di area |
|:---|:---|
| perintah di dalam `Mulai` | kode |
| `jumlah` | static |
| `a` | stack |
| `x` (address-nya) | stack |
| isi array 3 dan 4 | heap |

## Kenapa dipisah?

Karena umur dan aturannya berbeda. Area kode, misalnya, biasanya hanya boleh dibaca dan dijalankan, supaya perintahnya tidak tertimpa data.

## Yang perlu diingat

- Empat area: kode, static, stack, heap.
- Di .NET, letak sebenarnya diatur runtime. Ini gambaran supaya mudah dipahami.

## Definisi (untuk interview)

- **Memory layout** sebuah program adalah pembagian memorinya menjadi beberapa area: kode (*text segment*), data static, heap, dan stack.
  - *English:* A program's **memory layout** is the division of its memory into regions: code (the text segment), static data, the heap, and the stack.
- **Lifetime** (umur) adalah rentang waktu sejak sebuah variable atau object mendapat tempat di memori sampai tempat itu dibebaskan.
  - *English:* **Lifetime** is the period from when a variable or object is given space in memory until that space is freed.
- **Code segment** (*text segment*) adalah area memori yang menyimpan instruksi program. Biasanya hanya boleh dibaca dan dijalankan, tidak boleh ditulisi.
  - *English:* The **code segment** (text segment) is the region of memory that holds the program's instructions. It is usually read-only and executable.

---

[Sebelumnya](16-struct.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](../bab-07-menjalankan-program/01-program-pertama.md)
