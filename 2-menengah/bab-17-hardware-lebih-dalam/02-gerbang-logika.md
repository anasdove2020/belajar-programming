# 17.2 Gerbang Logika

> **Ibaratnya:** Pintu dengan aturan. Ada pintu yang terbuka kalau dua orang menekan tombol, ada yang cukup satu orang.

Beberapa transistor digabung menjadi **gerbang logika**: menerima 0 atau 1, lalu mengeluarkan 0 atau 1.

## AND: dua-duanya harus 1

| A&emsp;&emsp; | B&emsp;&emsp; | Hasil |
|:---|:---|:---|
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | **1** |

Seperti dua saklar pada satu jalur: lampu menyala kalau keduanya ditekan.

## OR: cukup salah satu

| A&emsp;&emsp; | B&emsp;&emsp; | Hasil |
|:---|:---|:---|
| 0 | 0 | 0 |
| 0 | 1 | **1** |
| 1 | 0 | **1** |
| 1 | 1 | **1** |

## NOT: dibalik

| A&emsp;&emsp; | Hasil |
|:---|:---|
| 0 | 1 |
| 1 | 0 |

## XOR: harus berbeda

| A&emsp;&emsp; | B&emsp;&emsp; | Hasil |
|:---|:---|:---|
| 0 | 0 | 0 |
| 0 | 1 | **1** |
| 1 | 0 | **1** |
| 1 | 1 | 0 |

## Di C# juga ada

```csharp
Console.WriteLine(1 & 1);     // 1, AND
Console.WriteLine(1 | 0);     // 1, OR
Console.WriteLine(1 ^ 1);     // 0, XOR
```

## Yang perlu diingat

- Transistor digabung menjadi gerbang, gerbang digabung menjadi bagian CPU.

## Definisi (untuk interview)

- **Gerbang logika** (*logic gate*) adalah rangkaian yang menjalankan satu operasi Boolean, yaitu menghasilkan satu output biner dari satu atau lebih input biner.
  - *English:* A **logic gate** is a circuit that performs a Boolean operation, producing one binary output from one or more binary inputs.

---

[Sebelumnya](01-transistor.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](03-adder.md)
