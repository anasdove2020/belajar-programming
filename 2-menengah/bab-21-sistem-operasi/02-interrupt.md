# 21.2 Interrupt

> **Ibaratnya:** Bel pintu. Kamu tidak perlu mengecek pintu setiap menit. Kalau ada tamu, belnya berbunyi.

CPU sedang mengerjakan program, lalu kamu menekan tombol keyboard. Bagaimana CPU tahu?

| Cara&emsp;&emsp; | Artinya&emsp;&emsp; | Masalahnya |
|:---|:---|:---|
| **Polling** | CPU bertanya terus: "ada tombol?" | membuang waktu |
| **Interrupt** | alat memberi tahu CPU | tidak ada yang terbuang |

## Yang terjadi saat interrupt

| Urutan&emsp;&emsp; | Yang dilakukan CPU |
|:---|:---|
| 1 | menyelesaikan perintah yang sedang dikerjakan |
| 2 | menyimpan program counter dan keadaannya |
| 3 | melompat ke kode sistem operasi untuk interrupt itu |
| 4 | mengambil tombol yang ditekan |
| 5 | mengembalikan keadaan tadi, lalu lanjut |

Mirip menjalankan method, tetapi yang memulainya bukan programmu.

## Siapa saja yang memakainya?

Keyboard, mouse, disk yang selesai membaca, dan kartu jaringan. Ada juga **timer** yang berbunyi secara teratur, supaya sistem operasi bisa membagi giliran.

## Yang perlu diingat

- Interrupt = alat memberi tahu CPU.
- Program yang terganggu lanjut lagi seolah tidak terjadi apa-apa.

## Definisi (untuk interview)

- **Interrupt** adalah sinyal yang membuat CPU menghentikan sementara pekerjaannya untuk menangani suatu kejadian.
  - *English:* An **interrupt** is a signal that makes the CPU pause its current work to handle an event.
- **Interrupt handler** adalah kode yang dijalankan untuk menangani interrupt itu.
  - *English:* An **interrupt handler** is the code that runs to handle that interrupt.

---

[Sebelumnya](01-kernel-dan-system-call.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](03-driver.md)
