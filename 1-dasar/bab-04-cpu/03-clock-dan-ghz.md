# 4.3 Clock dan GHz

Di latihan baris-berbaris, ada yang menghitung: "satu, dua, satu, dua". Semua orang melangkah bersamaan mengikuti hitungan itu.

Di dalam CPU juga ada yang seperti itu. Namanya **clock**, yaitu detak listrik yang teratur. Setiap detak, bagian-bagian CPU maju satu langkah.

## Kenapa perlu detak?

Listrik butuh waktu untuk sampai. Kalau satu bagian membaca sebelum bagian lain selesai, hasilnya salah. Detak memastikan semuanya siap sebelum melangkah lagi.

## GHz

| Tulisan&emsp;&emsp; | Artinya |
|:---|:---|
| 1 Hz | 1 detak setiap detik |
| 1 GHz | 1 miliar detak setiap detik |
| 3 GHz | 3 miliar detak setiap detik |

Dalam satu detak di CPU 3 GHz, cahaya hanya sempat berjalan sekitar 10 cm.

## Satu detak = satu perintah?

Tidak selalu. Ada perintah yang butuh beberapa detak. CPU modern juga bisa menyelesaikan beberapa perintah dalam satu detak.

Jadi GHz lebih besar **belum tentu** lebih cepat, kalau jenis CPU-nya berbeda.

## Yang perlu diingat

- Clock = detak yang mengatur langkah CPU.
- GHz = berapa miliar detak setiap detik.

## Definisi (untuk interview)

- **Clock** adalah sinyal berkala yang menyelaraskan kerja rangkaian di dalam CPU.
- **Clock speed** adalah jumlah siklus clock per detik. 1 GHz berarti satu miliar siklus per detik. Ini bukan satu-satunya penentu kecepatan, karena jumlah instruksi per siklus juga berpengaruh.

---

[Sebelumnya](02-yang-bisa-dikerjakan-cpu.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](04-register.md)
