# 20.6 Page Fault dan Pagefile

> **Ibaratnya:** Meja penuh, jadi buku yang jarang dipakai dipindahkan ke lemari. Saat dibutuhkan, diambil lagi. Mejanya seolah lebih luas, tetapi bolak-baliknya lama.

Kalau page yang dicari **belum ada di RAM**, terjadi **page fault**. Ini biasanya bukan error:

| Urutan&emsp;&emsp; | Yang terjadi |
|:---|:---|
| 1 | Program membaca sebuah address |
| 2 | Page table: "page ini tidak ada di RAM" |
| 3 | CPU berhenti sebentar dan memanggil sistem operasi |
| 4 | Sistem operasi menyiapkan page-nya |
| 5 | Program lanjut, tanpa tahu apa yang terjadi |

## Saat RAM penuh

Page yang lama tidak dipakai dipindahkan ke file di disk, namanya **pagefile** (di Linux: **swap**).

Disk jauh lebih lambat. Kalau terlalu sering bolak-balik, komputer terasa sangat lambat. Keadaan ini namanya **thrashing**. Solusinya: tutup program, atau tambah RAM.

## Program juga dimuat sedikit demi sedikit

Saat membuka program besar, tidak semuanya langsung masuk RAM. Bagian yang disentuh saja yang dimuat, lewat page fault. Jadi lebih cepat terbuka.

## Yang perlu diingat

- Page fault = page belum ada di RAM, lalu disiapkan.
- Pagefile membuat RAM seolah lebih besar, tetapi lambat.

## Definisi (untuk interview)

- **Page fault** adalah exception dari CPU saat program mengakses page yang belum tersedia di memori fisik atau melanggar izinnya, lalu ditangani sistem operasi.
  - *English:* A **page fault** is a CPU exception raised when a program accesses a page that is not available in physical memory or violates its permissions, and it is handled by the operating system.
- **Pagefile** (*swap*) adalah ruang di disk untuk menampung page yang dipindahkan dari RAM.
  - *English:* A **pagefile** (swap) is disk space that holds pages moved out of RAM.

---

[Sebelumnya](05-virtual-memory.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](07-access-violation.md)
