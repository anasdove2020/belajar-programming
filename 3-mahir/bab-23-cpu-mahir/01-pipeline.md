# 23.1 Pipeline

> **Ibaratnya:** Mencuci baju. Selagi baju pertama dijemur, baju kedua sudah masuk mesin cuci. Tidak perlu menunggu yang pertama kering.

Satu perintah dikerjakan dalam beberapa tahap. Daripada menunggu satu perintah selesai, CPU **menumpuk** pekerjaannya.

| Detak&emsp;&emsp; | Perintah 1&emsp;&emsp; | Perintah 2&emsp;&emsp; | Perintah 3 |
|:---|:---|:---|:---|
| 1 | fetch | | |
| 2 | decode | fetch | |
| 3 | execute | decode | fetch |
| 4 | simpan | execute | decode |
| 5 | | simpan | execute |
| 6 | | | simpan |

Tanpa pipeline: 3 perintah x 4 tahap = 12 detak. Dengan pipeline: **6 detak**.

Waktu untuk satu perintah tidak berkurang. Yang bertambah adalah jumlah yang **selesai setiap detak**.

## Hazard: saat harus menunggu

| Jenis&emsp;&emsp; | Contohnya |
|:---|:---|
| **Data** | perintah 2 butuh hasil perintah 1 yang belum jadi |
| **Control** | ada lompatan, jadi perintah berikutnya belum pasti |
| **Structural** | dua perintah butuh bagian yang sama |

```csharp
int b = a + 1;
int c = b + 1;     // harus menunggu b
```

Untuk data hazard, CPU bisa mengirim hasil langsung dari ALU ke perintah berikutnya, tanpa menunggu disimpan. Namanya **forwarding**.

CPU sekarang punya sekitar 10 sampai 20 tahap.

## Yang perlu diingat

- Pipeline menambah hasil per detak, bukan mempercepat satu perintah.

## Definisi (untuk interview)

- **Instruction pipelining** adalah teknik membagi pengerjaan instruksi menjadi beberapa tahap yang tumpang tindih, sehingga beberapa instruksi diproses bersamaan di tahap berbeda.
  - *English:* **Instruction pipelining** is a technique that splits instruction processing into overlapping stages, so several instructions are in progress at different stages.
- **Pipeline hazard** adalah keadaan yang membuat instruksi berikutnya tidak bisa berjalan di siklus yang seharusnya.
  - *English:* A **pipeline hazard** is a situation that prevents the next instruction from executing in its expected cycle.

---

[Sebelumnya](../bab-22-banyak-pekerjaan/04-lock-dan-deadlock.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](02-branch-prediction.md)
