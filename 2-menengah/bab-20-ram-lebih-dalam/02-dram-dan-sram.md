# 20.2 DRAM dan SRAM

> **Ibaratnya:** DRAM seperti ember bocor yang murah. SRAM seperti saklar: lebih mahal, tetapi tidak perlu diisi ulang.

Ada dua jenis memori di komputer:

|&emsp;&emsp; | DRAM&emsp;&emsp; | SRAM |
|:---|:---|:---|
| Dipakai untuk | RAM | cache di dalam CPU |
| Bahan untuk 1 bit | 1 transistor dan 1 kapasitor | umumnya 6 transistor |
| Perlu refresh? | ya | tidak |
| Kecepatan | lebih lambat | sangat cepat |
| Harga | murah | mahal |

SRAM memakai cara saling menjaga, seperti di [Cara Rangkaian Mengingat Satu Bit](../bab-17-hardware-lebih-dalam/04-mengingat-satu-bit.md).

## Kenapa RAM tidak dibuat dari SRAM semua?

Karena satu bit-nya butuh tempat jauh lebih besar. RAM 16 GB dari SRAM akan sangat mahal, besar, dan boros listrik.

Jadi dipakai gabungan: **sedikit SRAM yang cepat** di dekat CPU, dan **banyak DRAM yang murah** di luar.

## Yang perlu diingat

- RAM = DRAM. Cache = SRAM.
- Semakin cepat memorinya, semakin mahal dan semakin kecil ukurannya.

## Definisi (untuk interview)

- **DRAM** (*Dynamic RAM*) menyimpan bit di kapasitor dan perlu refresh. Padat dan murah, sehingga dipakai untuk memori utama.
  - *English:* **DRAM** (Dynamic RAM) stores bits in capacitors and needs refreshing. It is dense and cheap, so it is used for main memory.
- **SRAM** (*Static RAM*) menyimpan bit di rangkaian flip-flop dan tidak perlu refresh. Lebih cepat tetapi lebih mahal, sehingga dipakai untuk cache.
  - *English:* **SRAM** (Static RAM) stores bits in flip-flop circuits and does not need refreshing. It is faster but more expensive, so it is used for caches.

---

[Sebelumnya](01-sel-memori-dan-refresh.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](03-kecepatan-ram.md)
