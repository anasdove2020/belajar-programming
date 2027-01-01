# 17.7 Layar dan GPU

> **Ibaratnya:** CPU seperti satu profesor. GPU seperti seribu murid SD. Untuk soal sulit, panggil profesor. Untuk sejuta soal mudah, panggil murid-murid itu.

## Layar terdiri dari titik

Satu titik namanya **pixel**. Setiap pixel punya tiga warna, dan masing-masing biasanya 1 byte:

| Merah&emsp;&emsp; | Hijau&emsp;&emsp; | Biru&emsp;&emsp; | Warnanya |
|:---|:---|:---|:---|
| 255 | 0 | 0 | merah |
| 255 | 255 | 0 | kuning |
| 255 | 255 | 255 | putih |
| 0 | 0 | 0 | hitam |

Jadi gambar di layar juga **angka di memori**.

## Kenapa butuh GPU?

Layar 1920 x 1080 punya sekitar 2 juta pixel. Kalau diganti 60 kali per detik, ada lebih dari 120 juta pixel setiap detik.

Hitungan setiap pixel itu mudah dan mirip. Cocok dikerjakan bersamaan oleh banyak bagian kecil.

|&emsp;&emsp; | CPU&emsp;&emsp; | GPU |
|:---|:---|:---|
| Jumlah pekerja | sedikit, sangat kuat | ribuan, sederhana |
| Cocok untuk | pekerjaan berurutan dan bercabang | hitungan sama untuk banyak data |

## Yang perlu diingat

- Gambar = angka warna untuk setiap pixel.
- GPU kuat karena mengerjakan banyak hal mirip sekaligus.

## Definisi (untuk interview)

- **Pixel** adalah elemen terkecil dari sebuah gambar digital.
  - *English:* A **pixel** is the smallest element of a digital image.
- **GPU** (*Graphics Processing Unit*) adalah prosesor dengan banyak unit hitung paralel, awalnya untuk mengolah grafis.
  - *English:* A **GPU** (Graphics Processing Unit) is a processor with many parallel compute units, originally designed for graphics.

---

[Sebelumnya](06-hdd-dan-ssd.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](../bab-18-cpu-lebih-dalam/01-arti-32-bit-dan-64-bit.md)
