# 25.2 TLB dan Huge Page

> **Ibaratnya:** Buku telepon itu tebal. Nomor yang sering dipakai kamu tulis di kertas kecil di meja.

Setiap address harus diterjemahkan lewat page table, dan page table itu sendiri ada di RAM. Di x64 biasanya ada 4 tingkat, jadi satu kali membaca bisa berarti 4 kali membaca tambahan.

Supaya tidak lambat, CPU menyimpan terjemahan terakhir di cache khusus bernama **TLB**.

|&emsp;&emsp; | Artinya |
|:---|:---|
| **TLB hit** | terjemahan sudah ada, hampir tanpa biaya |
| **TLB miss** | harus membaca page table |

## TLB itu kecil

Misalnya ada 1.500 tempat. Dengan page 4 KB, yang tercakup hanya sekitar 6 MB. Program yang melompat-lompat di data 1 GB akan sering miss.

## Huge page

Page dibuat lebih besar, misalnya **2 MB**:

| Ukuran page&emsp;&emsp; | 1.500 tempat mencakup |
|:---|:---|
| 4 KB | sekitar 6 MB |
| 2 MB | sekitar 3 GB |

Kekurangannya, memori lebih mudah terbuang dan lebih sulit dicarikan tempat. Banyak dipakai di database.

## Yang perlu diingat

- TLB = cache untuk terjemahan address.
- Mengakses memori secara acak juga lambat karena TLB miss.

## Definisi (untuk interview)

- **TLB** (*Translation Lookaside Buffer*) adalah cache di CPU yang menyimpan hasil penerjemahan virtual address ke physical address.
  - *English:* The **TLB** (Translation Lookaside Buffer) is a CPU cache that stores translations from virtual to physical addresses.
- **Huge page** adalah page yang lebih besar dari ukuran biasa, misalnya 2 MB, sehingga satu entri TLB mencakup lebih banyak memori.
  - *English:* A **huge page** is a page larger than the usual size, such as 2 MB, so one TLB entry covers more memory.

---

[Sebelumnya](01-bank-dan-row-buffer.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](03-numa.md)
