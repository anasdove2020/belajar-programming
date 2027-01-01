# 8.4 Else, Else If, dan Switch

> **Ibaratnya:** Seperti persimpangan: kalau tidak belok kiri, belok kanan.

## else: kalau tidak

```csharp
int nilai = 60;

if (nilai >= 70)
{
    Console.WriteLine("Lulus");
}
else
{
    Console.WriteLine("Tidak lulus");
}
```

Selalu tepat **satu** yang dijalankan.

## else if: lebih dari dua pilihan

```csharp
int nilai = 80;

if (nilai >= 90)
{
    Console.WriteLine("A");
}
else if (nilai >= 70)
{
    Console.WriteLine("B");
}
else
{
    Console.WriteLine("C");
}
```

Diperiksa dari atas. Begitu ada yang `true`, sisanya **dilewati**. Karena itu urutannya penting: kalau `nilai >= 70` ditaruh paling atas, nilai 95 pun mendapat B.

## switch: memilih dari daftar nilai

```csharp
int hari = 2;

switch (hari)
{
    case 1:
        Console.WriteLine("Senin");
        break;
    case 2:
        Console.WriteLine("Selasa");
        break;
    default:
        Console.WriteLine("Hari lain");
        break;
}
```

`break` artinya selesai, keluar dari switch. `default` dijalankan kalau tidak ada yang cocok.

## Yang perlu diingat

- `if` untuk syarat bebas, `switch` untuk mencocokkan nilai tertentu.
- `else if` diperiksa berurutan dari atas.

## Definisi (untuk interview)

- **if-else** adalah percabangan yang memilih blok kode berdasarkan kondisi.
  - *English:* **if-else** is a branching statement that chooses a block of code based on a condition.
- **switch** adalah percabangan yang mencocokkan satu nilai dengan beberapa pilihan (*case*).
  - *English:* **switch** is a branching statement that matches one value against several cases.

---

[Sebelumnya](03-konversi-tipe.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](05-logika.md)
