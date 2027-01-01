# 20.3 Kecepatan RAM: Latency dan Bandwidth

> **Ibaratnya:** Memesan air galon. Latency adalah berapa lama sampai truknya datang. Bandwidth adalah berapa banyak galon yang dibawa.

| Istilah&emsp;&emsp; | Artinya |
|:---|:---|
| **Latency** | lama menunggu sampai data pertama datang |
| **Bandwidth** | banyaknya data setiap detik |

Keduanya berbeda. Truk besar yang datangnya lama punya bandwidth besar, tetapi latency-nya buruk.

## Membaca tulisan di keping RAM

Contoh: **DDR5-5600 CL46**

| Bagian&emsp;&emsp; | Artinya |
|:---|:---|
| DDR5 | generasi kelima |
| 5600 | 5.600 juta kiriman setiap detik |
| CL46 | menunggu 46 detak sebelum data keluar |

**Bandwidth:** satu kiriman 8 byte, jadi 5.600 juta x 8 byte = sekitar 44,8 GB setiap detik untuk satu jalur.

**Latency:** DDR mengirim dua kali per detak, jadi detaknya 2.800 juta per detik. Menunggu 46 detak berarti sekitar 16 nanodetik. Itu baru satu bagian dari seluruh waktu tunggu.

DDR4-3200 CL16 menunggu sekitar 10 nanodetik. Jadi generasi baru membawa **lebih banyak**, tetapi belum tentu **lebih cepat datang**.

## Dual channel

Dua keping RAM yang dipasang di jalur berbeda bisa mengirim bersamaan. Seperti dua truk: yang dibawa dua kali lipat, tetapi lama datangnya sama.

## Yang perlu diingat

- Latency = lama menunggu. Bandwidth = banyaknya.

## Definisi (untuk interview)

- **Latency** adalah waktu tunggu dari permintaan sampai data mulai diterima.
  - *English:* **Latency** is the delay between a request and the start of the data arriving.
- **Bandwidth** adalah jumlah data maksimum yang bisa dipindahkan per satuan waktu.
  - *English:* **Bandwidth** is the maximum amount of data that can be transferred per unit of time.

---

[Sebelumnya](02-dram-dan-sram.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](04-alignment.md)
