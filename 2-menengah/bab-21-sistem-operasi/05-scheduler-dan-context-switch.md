# 21.5 Scheduler dan Context Switch

> **Ibaratnya:** Satu guru dengan 20 murid. Setiap murid dapat giliran sebentar. Karena gantinya cepat, semua merasa diperhatikan.

Core CPU hanya beberapa, tetapi thread-nya ribuan. Bagian sistem operasi yang membagi giliran namanya **scheduler**.

## Cara membaginya

| Urutan&emsp;&emsp; | Yang terjadi |
|:---|:---|
| 1 | Thread A mendapat giliran beberapa milidetik |
| 2 | Timer berbunyi (interrupt) |
| 3 | Scheduler memilih thread berikutnya |
| 4 | Thread B mendapat giliran |

Kalau thread A harus menunggu disk, gilirannya langsung diberikan ke yang lain.

## Context switch

Saat berganti, keadaan A harus disimpan supaya nanti bisa dilanjutkan:

| Disimpan&emsp;&emsp; | Kenapa |
|:---|:---|
| program counter | sampai perintah mana |
| stack pointer | di mana stack-nya |
| register lain | angka yang sedang dipegang |

Lalu keadaan B dimasukkan. Ini namanya **context switch**.

## Ada biayanya

Selama berganti, tidak ada pekerjaan yang maju. Isi cache juga menjadi kurang cocok untuk thread baru. Jadi membuat ribuan thread justru bisa memperlambat program.

## Yang perlu diingat

- Scheduler membagi giliran.
- Context switch = simpan keadaan lama, masukkan keadaan baru.

## Definisi (untuk interview)

- **Scheduler** adalah bagian sistem operasi yang menentukan thread mana yang mendapat giliran CPU.
  - *English:* The **scheduler** is the part of the operating system that decides which thread runs on the CPU next.
- **Context switch** adalah menyimpan keadaan thread yang sedang berjalan dan memuat keadaan thread lain.
  - *English:* A **context switch** is saving the state of the running thread and loading the state of another.

---

[Sebelumnya](04-process-di-sistem-operasi.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](06-file-system.md)
