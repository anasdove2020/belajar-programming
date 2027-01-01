# 5.8 Memilih float, double, atau decimal

> **Ibaratnya:** Seperti memilih alat ukur. Menimbang emas perlu timbangan teliti, menimbang beras cukup yang biasa.

## Jawaban singkat

```
Uang atau harus tepat persis  ->  decimal
Angka berkoma lainnya         ->  double
Harus hemat memori            ->  float
```

## Perbandingan

| Tipe&emsp;&emsp; | Byte&emsp;&emsp; | Ketelitian&emsp;&emsp; | Contoh pemakaian |
|:---|:---|:---|:---|
| float | 4 | sekitar 7 angka | game, grafik 3D |
| double | 8 | sekitar 15 angka | jarak, suhu, statistik |
| decimal | 16 | sekitar 28 angka | harga, gaji, pajak |

## Kenapa 0.1 + 0.2 bukan 0.3?

Di `double`, hasilnya **0.30000000000000004**. Penyebabnya:

1. 0.1 dan 0.2 tidak pernah selesai di biner.
2. Tempatnya terbatas, jadi keduanya dibulatkan **saat disimpan**.
3. Saat dijumlahkan, melesetnya ikut terjumlah, lalu dibulatkan sekali lagi.

Di `decimal`, yang dihitung adalah 1 + 2 = 3 dengan 1 angka di belakang koma. Hasilnya tepat 0.3.

Itulah kenapa uang tidak boleh memakai `double`.

## Kenapa tidak decimal untuk semuanya?

Ukurannya dua kali `double`, dan hitungannya jauh lebih lambat.

## Kapan float?

Kalau **jumlah angkanya** sangat banyak, bukan kalau nilainya besar:

```
100 juta angka float   = 400 MB
100 juta angka double  = 800 MB
```

Syaratnya, ketelitian 7 angka sudah cukup. Kalau ragu, pakai `double`.

## Yang perlu diingat

- Uang: `decimal`. Lainnya: `double`.
- `float` hanya kalau ada alasan khusus.

## Definisi (untuk interview)

- **Precision** (ketelitian) adalah banyaknya digit yang bisa disimpan dengan benar oleh sebuah tipe data.
  - *English:* **Precision** is the number of digits a data type can store correctly.
- **Rounding error** adalah selisih antara nilai sebenarnya dan nilai yang tersimpan karena pembulatan. Jawaban singkat interview: `decimal` untuk uang, `double` untuk perhitungan umum dan ilmiah, `float` jika memori atau kecepatan lebih penting daripada ketelitian.
  - *English:* **Rounding error** is the difference between the true value and the stored value caused by rounding. Short interview answer: use `decimal` for money, `double` for general and scientific calculations, and `float` when memory or speed matters more than precision.

---

[Sebelumnya](07-decimal.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](09-char.md)
