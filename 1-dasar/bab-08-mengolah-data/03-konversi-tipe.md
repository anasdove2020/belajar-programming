# 8.3 Konversi Tipe

> **Ibaratnya:** Seperti menuang air ke gelas lain. Kalau gelasnya lebih kecil, sebagian tumpah.

Memindahkan nilai dari satu tipe ke tipe lain.

## Dari kecil ke besar: otomatis

```csharp
int a = 5;
long b = a;
double c = a;
Console.WriteLine(b + c);     // 10
```

Aman, karena tempat tujuannya selalu cukup.

## Dari besar ke kecil: harus diminta

```csharp
double a = 9.7;
int b = (int)a;
Console.WriteLine(b);         // 9
```

`(int)` disebut **cast**. Artinya: "saya tahu ada yang bisa hilang, lakukan saja". Bagian komanya dibuang, bukan dibulatkan. Untuk membulatkan, pakai `Math.Round`.

Kalau nilainya tidak muat, hasilnya salah tanpa peringatan:

```csharp
int besar = 300;
byte kecil = (byte)besar;
Console.WriteLine(kecil);     // 44
```

300 = `00000001 00101100`. `byte` hanya mengambil 8 bit terakhir, yaitu `00101100` = 44.

## Tulisan dan angka

```csharp
int a = int.Parse("25");      // tulisan ke angka
string s = a.ToString();      // angka ke tulisan
Console.WriteLine(a + 1);     // 26
Console.WriteLine(s + 1);     // 251
```

`int.Parse("abc")` membuat program error. Untuk ketikan pengguna, `TryParse` lebih aman:

```csharp
if (int.TryParse("abc", out int hasil))
{
    Console.WriteLine(hasil);
}
else
{
    Console.WriteLine("bukan angka");
}
```

## Yang perlu diingat

- Kecil ke besar: otomatis. Besar ke kecil: pakai cast.
- Cast `double` ke `int` membuang koma.
- Untuk tulisan ke angka, pakai `Parse` atau `TryParse`, bukan cast.

## Definisi (untuk interview)

- **Implicit conversion** adalah konversi tipe otomatis oleh compiler, umumnya karena aman.
  - *English:* An **implicit conversion** is a type conversion done automatically by the compiler, generally because it is safe.
- **Explicit conversion** (*casting*) adalah konversi yang harus ditulis programmer, karena bisa kehilangan data atau gagal.
  - *English:* An **explicit conversion** (casting) is a conversion the programmer must write, because it may lose data or fail.
- **Parsing** adalah mengubah teks menjadi data bertipe tertentu.
  - *English:* **Parsing** is converting text into data of a specific type.

---

[Sebelumnya](02-operator-hitung.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](04-else-dan-switch.md)
