# 54. Jenis Kesalahan

| Jenis&emsp;&emsp; | Kapan ketahuan&emsp;&emsp; | Contoh |
|:---|:---|:---|
| Error saat build | sebelum program jalan | lupa `;`, tipe tidak cocok |
| Error saat jalan | saat baris itu dijalankan | membuka `null`, index melewati batas |
| Hasil salah | tidak ada pesan apa pun | rata-rata dihitung keliru |

Yang ketiga paling berbahaya, karena program terlihat baik-baik saja.

## Contoh hasil yang salah

```csharp
int a = 5;
int b = 2;
double rata = (a + b) / 2;
Console.WriteLine(rata);         // 3, seharusnya 3.5
```

`(a + b) / 2` dihitung sebagai `int` dulu, jadi komanya sudah hilang sebelum masuk ke `double`. Perbaikannya: bagi dengan `2.0`.

## Cara mencarinya

1. Tentukan hasil yang **seharusnya**, hitung dengan tangan.
2. Cari input terkecil yang sudah menghasilkan salah.
3. Periksa nilai di tengah jalan, baris demi baris.
4. Baris pertama yang nilainya tidak sesuai dugaan adalah tempat masalahnya.

## Yang perlu diingat

- Lebih baik ketahuan saat build daripada saat jalan.
- Program yang tidak error belum tentu benar.

---

[Sebelumnya](53-recursion.md) | [Daftar isi](daftar-isi.md) | [Berikutnya](55-debugger.md)
