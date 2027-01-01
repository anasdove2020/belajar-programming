# 2.5 Satuan Ukuran: KB, MB, GB

Kita menimbang beras dengan gram dan kilogram. Data ditimbang dengan **byte**.

| Satuan&emsp;&emsp; | Isinya&emsp;&emsp; | Kira-kira |
|:---|:---|:---|
| 1 byte | 8 bit | satu huruf biasa di file teks |
| 1 KB | 1.024 byte | satu halaman teks pendek |
| 1 MB | 1.024 KB | satu foto kecil |
| 1 GB | 1.024 MB | satu film pendek |
| 1 TB | 1.024 GB | isi satu disk |

## Kenapa 1.024, bukan 1.000?

Karena komputer memakai pola bit, dan jumlahnya selalu dikali dua:

```
2, 4, 8, 16, 32, 64, 128, 256, 512, 1.024
```

Yang paling dekat dengan 1.000 adalah **1.024**.

## Kenapa disk 1 TB terlihat hanya 931 GB?

Pabrik disk menghitung dengan 1.000, sedangkan Windows menghitung dengan 1.024. Isinya sama, cara menghitungnya yang berbeda.

(Supaya tidak bingung, ada nama khusus untuk yang 1.024: KiB, MiB, dan GiB.)

## Yang perlu diingat

- Urutannya: byte, KB, MB, GB, TB.
- Di dalam komputer, setiap naik satu tingkat dikali 1.024.

## Definisi (untuk interview)

- **Kilobyte, megabyte, gigabyte** adalah satuan jumlah data. Menurut standar SI, setiap tingkat bernilai 1.000 kali tingkat sebelumnya.
  - *English:* **Kilobyte, megabyte, and gigabyte** are units of data size. In the SI standard, each unit is 1,000 times the previous one.
- **Kibibyte, mebibyte, gibibyte** (KiB, MiB, GiB) adalah satuan standar IEC yang setiap tingkatnya bernilai 1.024 kali. Dalam praktik, RAM dan Windows sering menulis KB, MB, GB untuk hitungan 1.024 ini.
  - *English:* **Kibibyte, mebibyte, and gibibyte** (KiB, MiB, GiB) are IEC standard units, where each one is 1,024 times the previous one. In practice, RAM sizes and Windows often use KB, MB, and GB for these 1,024-based values.

---

[Sebelumnya](04-heksadesimal.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](../bab-03-ram/01-ram-dan-memory-location.md)
