# 25.1 Bank dan Row Buffer

> **Ibaratnya:** Membaca buku. Membuka halaman baru itu lama. Membaca baris lain di halaman yang sama itu cepat.

Chip RAM dibagi menjadi beberapa **bank**, dan setiap bank adalah tabel besar berisi baris dan kolom.

Untuk membaca satu data:

| Urutan&emsp;&emsp; | Yang terjadi&emsp;&emsp; | Istilahnya |
|:---|:---|:---|
| 1 | tutup baris sebelumnya | precharge |
| 2 | buka baris yang dicari, salin ke **row buffer** | activate |
| 3 | ambil kolomnya | read |

Kalau data berikutnya ada di baris yang **sama**, langkah 1 dan 2 dilewati.

| Keadaan&emsp;&emsp; | Yang dikerjakan |
|:---|:---|
| **Row hit** | langkah 3 saja |
| **Row miss** | ketiganya |

Jadi RAM tidak benar-benar sama cepat untuk semua address. Membaca berurutan lebih cepat daripada melompat-lompat.

## Kenapa ada banyak bank?

Supaya bisa bekerja bergantian. Selagi satu bank membuka baris, bank lain mengirim data. Memory controller juga boleh menukar urutan permintaan supaya lebih banyak row hit.

## Dua alasan array cepat

1. Satu cache line memuat beberapa data.
2. Data berikutnya sering ada di baris RAM yang sama, dan CPU bisa mengambilnya lebih dulu (**prefetch**).

## Yang perlu diingat

- Baris yang sudah terbuka jauh lebih cepat dibaca.

## Definisi (untuk interview)

- **Memory bank** adalah bagian chip DRAM yang bisa bekerja cukup mandiri, tersusun dari baris dan kolom sel.
  - *English:* A **memory bank** is a section of a DRAM chip that can operate fairly independently, organized into rows and columns of cells.
- **Row buffer** adalah penampung isi baris yang sedang terbuka. **Row hit** berarti data ada di baris yang sudah terbuka, sehingga lebih cepat.
  - *English:* A **row buffer** holds the contents of the currently open row. A **row hit** means the data is in the row that is already open, so access is faster.

---

[Sebelumnya](../bab-24-kode-mesin-dan-compiler-mahir/04-membuat-penerjemah-sendiri.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](02-tlb-dan-huge-page.md)
