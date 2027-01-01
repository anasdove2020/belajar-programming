# 9.3 Return

> **Ibaratnya:** Seperti menyuruh teman membeli roti, lalu ia kembali membawa rotinya.

`return` memberikan hasil method kepada yang memanggilnya.

```csharp
int hasil = Tambah(2, 3);
Console.WriteLine(hasil);         // 5

int Tambah(int a, int b)
{
    return a + b;
}
```

`int` di depan nama method berarti hasilnya bertipe `int`. Kalau tidak ada hasil, tulis `void`.

## return juga mengakhiri method

```csharp
Console.WriteLine(Nilai(80));     // Lulus
Console.WriteLine(Nilai(60));     // Tidak lulus

string Nilai(int n)
{
    if (n >= 70)
    {
        return "Lulus";
    }
    return "Tidak lulus";
}
```

Kalau `n` 80, method berakhir di `return` pertama. Baris setelahnya tidak dijalankan.

## Menampilkan atau mengembalikan?

|&emsp;&emsp; | `Console.WriteLine`&emsp;&emsp; | `return` |
|:---|:---|:---|
| Yang menerima | orang yang melihat layar | kode yang memanggil |
| Bisa dihitung lagi | tidak | ya |

Method yang menghitung sebaiknya memakai `return`, supaya hasilnya bisa dipakai di mana saja.

## Yang perlu diingat

- `return` = berikan hasil, lalu selesai.
- Tipe di depan nama method harus cocok dengan yang dikembalikan.

## Definisi (untuk interview)

- **Return value** adalah nilai yang dikembalikan method kepada pemanggilnya.
  - *English:* A **return value** is the value a method gives back to its caller.
- **void** menandakan bahwa method tidak mengembalikan nilai.
  - *English:* **void** indicates that a method does not return a value.

---

[Sebelumnya](02-parameter.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](04-scope.md)
