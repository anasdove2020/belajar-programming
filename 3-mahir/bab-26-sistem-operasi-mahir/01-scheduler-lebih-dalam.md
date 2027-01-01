# 26.1 Scheduler Lebih Dalam

> **Ibaratnya:** UGD rumah sakit. Yang gawat didahulukan, tetapi yang sakit ringan juga tidak boleh menunggu selamanya.

## Prioritas

Windows punya 32 tingkat prioritas, dari 0 sampai 31. Thread siap dengan prioritas **tertinggi** berjalan lebih dulu. Yang sama tinggi bergantian.

Scheduler bisa menghentikan thread di tengah jalan. Namanya **preemptive**. Jadi satu program yang macet tidak menahan semuanya.

## Masalah 1: starvation

Thread berprioritas rendah tidak pernah kebagian giliran. Windows mengatasinya dengan **menaikkan sementara** prioritas thread yang sudah lama menunggu.

## Masalah 2: priority inversion

| Thread&emsp;&emsp; | Prioritas&emsp;&emsp; | Keadaannya |
|:---|:---|:---|
| A | tinggi | menunggu kunci milik C |
| B | sedang | terus berjalan |
| C | rendah | memegang kunci, tetapi tidak dapat giliran karena B |

Akibatnya, A yang paling penting malah tertahan oleh B. Masalah ini pernah membuat wahana **Mars Pathfinder** berulang kali restart pada 1997. Perbaikannya: C meminjam prioritas A selama memegang kunci (**priority inheritance**).

## Adil atau cepat?

| Giliran&emsp;&emsp; | Kelebihan&emsp;&emsp; | Kekurangan |
|:---|:---|:---|
| pendek | terasa responsif | banyak waktu habis untuk berganti |
| panjang | lebih efisien | terasa lambat merespons |

Karena itu Windows untuk laptop umumnya memakai giliran lebih pendek daripada Windows Server.

## Yang perlu diingat

- Di C#, jarang perlu mengubah prioritas thread. Salah memakainya bisa menimbulkan masalah di atas.

## Definisi (untuk interview)

- **Preemptive scheduling** adalah penjadwalan ketika sistem operasi bisa menghentikan thread yang sedang berjalan untuk memberi giliran thread lain.
  - *English:* **Preemptive scheduling** is scheduling in which the operating system can interrupt a running thread to give another thread a turn.
- **Starvation** adalah keadaan ketika sebuah thread terus-menerus tidak mendapat giliran.
  - *English:* **Starvation** occurs when a thread continually fails to get a turn.
- **Priority inversion** adalah keadaan ketika thread berprioritas tinggi tertahan oleh thread berprioritas rendah yang memegang lock.
  - *English:* **Priority inversion** occurs when a high-priority thread is blocked by a low-priority thread that holds a lock.

---

[Sebelumnya](../bab-25-ram-mahir/09-span.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](02-komunikasi-antar-process.md)
