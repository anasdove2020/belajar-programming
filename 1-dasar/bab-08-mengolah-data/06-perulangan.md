# 8.6 Perulangan

> **Ibaratnya:** Seperti berlari keliling lapangan sampai jumlah putarannya cukup.

Perulangan menjalankan perintah yang sama berkali-kali.

## while: selama masih true

```csharp
int i = 1;
while (i <= 3)
{
    Console.WriteLine(i);
    i++;
}
```

Hasilnya 1, 2, 3.

| Putaran&emsp;&emsp; | `i`&emsp;&emsp; | `i <= 3`&emsp;&emsp; | Yang tampil |
|:---|:---|:---|:---|
| 1 | 1 | true | 1 |
| 2 | 2 | true | 2 |
| 3 | 3 | true | 3 |
| 4 | 4 | false | berhenti |

Kalau `i++` lupa ditulis, `i` selalu 1 dan perulangan **tidak pernah berhenti**.

## for: kalau jumlahnya sudah diketahui

```csharp
for (int i = 1; i <= 3; i++)
{
    Console.WriteLine(i);
}
```

Hasilnya sama. Tiga bagiannya:

| Bagian&emsp;&emsp; | Artinya&emsp;&emsp; | Dijalankan |
|:---|:---|:---|
| `int i = 1` | nilai awal | satu kali |
| `i <= 3` | syarat lanjut | sebelum setiap putaran |
| `i++` | perubahan | setelah setiap putaran |

## break dan continue

| Perintah&emsp;&emsp; | Artinya |
|:---|:---|
| `break` | keluar dari perulangan |
| `continue` | lewati sisa putaran ini, lanjut ke berikutnya |

## Apa yang terjadi di CPU?

Program counter **melompat ke atas** lagi selama syaratnya `true`. `if` melompat ke bawah, perulangan melompat ke atas.

## Yang perlu diingat

- `for` kalau jumlah putaran diketahui, `while` kalau tidak.
- Pastikan syaratnya suatu saat menjadi `false`.

## Definisi (untuk interview)

- **Loop** (perulangan) adalah struktur yang menjalankan blok kode berulang kali selama suatu kondisi terpenuhi.
  - *English:* A **loop** is a structure that repeats a block of code while a condition is met.
- **Infinite loop** adalah perulangan yang tidak pernah berhenti karena kondisinya selalu terpenuhi.
  - *English:* An **infinite loop** is a loop that never ends because its condition is always met.

---

[Sebelumnya](05-logika.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](07-perulangan-dan-array.md)
