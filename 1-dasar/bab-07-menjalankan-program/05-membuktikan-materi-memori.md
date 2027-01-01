# 7.5 Membuktikan Materi Memori

> **Ibaratnya:** Seperti percobaan IPA: jangan hanya percaya, buktikan sendiri.

Jangan hanya percaya catatan. Jalankan sendiri.

## Ukuran tipe data

```csharp
Console.WriteLine(sizeof(int));       // 4
Console.WriteLine(sizeof(double));    // 8
Console.WriteLine(sizeof(decimal));   // 16
Console.WriteLine(sizeof(char));      // 2
```

## Biner dan heksadesimal

```csharp
Console.WriteLine(55.ToString("B8"));   // 00110111
Console.WriteLine(76.ToString("X"));    // 4C
Console.WriteLine((int)'A');            // 65
```

## Little-endian

```csharp
byte[] isi = BitConverter.GetBytes(5);
Console.WriteLine(string.Join(" ", isi));   // 5 0 0 0
```

Byte paling kanan disimpan lebih dulu.

## Overflow

```csharp
byte b = 255;
b++;
Console.WriteLine(b);       // 0
```

## double dan decimal

```csharp
Console.WriteLine((0.1 + 0.2).ToString(System.Globalization.CultureInfo.InvariantCulture));     // 0.30000000000000004
Console.WriteLine((0.1m + 0.2m).ToString(System.Globalization.CultureInfo.InvariantCulture));   // 0.3
```

Bagian `ToString(...)` memastikan angkanya memakai titik, bukan koma.

## Value type dan reference type

```csharp
int a = 1;
int b = a;
b = 4;
Console.WriteLine(a);        // 1

int[] x = { 1, 2 };
int[] y = x;
y[0] = 4;
Console.WriteLine(x[0]);     // 4
Console.WriteLine(ReferenceEquals(x, y));   // True, address-nya sama
```

## Yang perlu diingat

- Kalau ragu, tulis program kecil dan lihat hasilnya.
- Tebak dulu hasilnya sebelum menjalankan. Kalau tebakanmu salah, di situ ada yang bisa dipelajari.

## Definisi (untuk interview)

- **Referential equality** adalah perbandingan apakah dua reference menunjuk ke object yang sama. Di C# bisa diperiksa dengan `object.ReferenceEquals`.
  - *English:* **Referential equality** checks whether two references point to the same object. In C#, you can check it with `object.ReferenceEquals`.
- **Value equality** adalah perbandingan apakah isi keduanya sama.
  - *English:* **Value equality** checks whether the contents of two values are the same.

---

[Sebelumnya](04-membaca-pesan-error.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](../bab-08-mengolah-data/01-if.md)
