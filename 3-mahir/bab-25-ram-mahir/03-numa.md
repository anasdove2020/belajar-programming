# 25.3 NUMA

> **Ibaratnya:** Dua dapur, masing-masing dengan kulkasnya. Mengambil dari kulkas sendiri cepat. Mengambil dari dapur sebelah harus berjalan dulu.

Server besar bisa punya lebih dari satu CPU, dan setiap CPU punya RAM yang terpasang dekat dengannya. Namanya **NUMA**: *Non-Uniform Memory Access*.

| RAM&emsp;&emsp; | Waktunya |
|:---|:---|
| milik CPU sendiri (**local**) | lebih cepat |
| milik CPU lain (**remote**) | lebih lambat, bisa sekitar 1,5 sampai 2 kali |

Semua RAM tetap bisa dipakai siapa saja. Yang berbeda hanya kecepatannya.

## Akibatnya

Kalau thread berjalan di CPU 1 tetapi datanya dibuat di RAM milik CPU 2, program lebih lambat tanpa ada yang terlihat salah.

## Yang membantu

- Sistem operasi berusaha menaruh memori dekat dengan thread yang memakainya.
- Server GC di .NET punya heap terpisah untuk setiap core, jadi lebih ramah NUMA.
- Database besar biasanya punya pengaturan khusus NUMA.

Di laptop biasa, hal ini umumnya tidak perlu dipikirkan.

## Yang perlu diingat

- Di server besar, letak memori ikut menentukan kecepatan.

## Definisi (untuk interview)

- **NUMA** (*Non-Uniform Memory Access*) adalah arsitektur multiprosesor yang waktu akses memorinya bergantung pada letak memori terhadap prosesor. Memori lokal lebih cepat daripada memori milik prosesor lain.
  - *English:* **NUMA** (Non-Uniform Memory Access) is a multiprocessor architecture in which memory access time depends on where the memory is relative to the processor. Local memory is faster than memory attached to another processor.

---

[Sebelumnya](02-tlb-dan-huge-page.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](04-memory-mapped-file.md)
