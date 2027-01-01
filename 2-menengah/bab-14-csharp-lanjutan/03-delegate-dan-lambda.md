# 14.3 Delegate dan Lambda

**Delegate** adalah variable yang isinya **method**.

```csharp
Func<int, int> hitung = KaliDua;
Console.WriteLine(hitung(4));        // 8

hitung = TambahSatu;
Console.WriteLine(hitung(4));        // 5

int KaliDua(int x) { return x * 2; }
int TambahSatu(int x) { return x + 1; }
```

`hitung = KaliDua` ditulis **tanpa tanda kurung**, karena method-nya disimpan, bukan dijalankan.

## Kenapa bisa?

Perintah program juga ada di RAM dan punya address. Jadi address method bisa disimpan, seperti address object.

## Lambda: method singkat tanpa nama

```csharp
Func<int, int> kaliDua = x => x * 2;
Console.WriteLine(kaliDua(4));       // 8
```

`x => x * 2` dibaca "terima x, kembalikan x kali 2".

## Tipe yang sering dipakai

| Tipe&emsp;&emsp; | Artinya |
|:---|:---|
| `Action` | tanpa parameter, tanpa hasil |
| `Action<int>` | menerima `int`, tanpa hasil |
| `Func<int>` | tanpa parameter, menghasilkan `int` |
| `Func<int, string>` | menerima `int`, menghasilkan `string` |

Pada `Func`, yang **terakhir** selalu tipe hasilnya.

## Dipakai untuk apa?

Mengirim "cara kerja" ke method lain:

```csharp
int[] x = { 1, 2, 3, 4 };
int[] genap = Array.FindAll(x, n => n % 2 == 0);
Console.WriteLine(string.Join(" ", genap));     // 2 4
```

## Yang perlu diingat

- Tanpa kurung: menyebut method. Dengan kurung: menjalankannya.

## Definisi (untuk interview)

- **Delegate** adalah tipe yang menyimpan reference ke method dengan parameter dan return type tertentu.
  - *English:* A **delegate** is a type that holds a reference to a method with a specific parameter list and return type.
- **Lambda expression** adalah cara singkat menulis fungsi tanpa nama, dengan tanda `=>`.
  - *English:* A **lambda expression** is a concise way to write an anonymous function, using `=>`.
- **Closure** adalah fungsi yang ikut membawa variable dari scope luarnya.
  - *English:* A **closure** is a function that captures variables from its outer scope.

---

[Sebelumnya](02-enum-dan-record.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](04-event.md)
