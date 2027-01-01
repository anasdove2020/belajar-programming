# 17.5 Motherboard dan Bus

> **Ibaratnya:** Motherboard seperti sebuah kota, dan bus seperti jalan rayanya.

**Motherboard** adalah papan tempat semua bagian dipasang. **Bus** adalah kumpulan jalur listrik yang menghubungkannya.

| Jalur membawa&emsp;&emsp; | Isinya |
|:---|:---|
| Address | mau ke mana |
| Data | apa yang dibawa |
| Control | baca atau tulis |

## Jalannya tidak sama cepat

| Jalur&emsp;&emsp; | Menghubungkan&emsp;&emsp; | Kecepatannya |
|:---|:---|:---|
| Bus memori | CPU dan RAM | sangat cepat |
| PCI Express | CPU dan GPU, CPU dan SSD cepat | cepat |
| USB | keyboard, mouse, flashdisk | lebih lambat |

Alat yang butuh banyak data diberi jalan yang lebih lebar dan lebih dekat ke CPU.

## Chipset

CPU tidak mengurus semua alat secara langsung. Ada chip pembantu bernama **chipset** yang mengurus alat-alat yang lebih lambat, seperti USB.

## Yang perlu diingat

- Bus = jalan untuk data.
- Komputer bisa lambat karena jalannya, bukan karena CPU-nya.

## Definisi (untuk interview)

- **Motherboard** adalah papan sirkuit utama yang menghubungkan semua komponen komputer.
  - *English:* A **motherboard** is the main circuit board that connects all the components of a computer.
- **Bus** adalah jalur komunikasi yang memindahkan data antar komponen.
  - *English:* A **bus** is a communication path that moves data between components.
- **Bottleneck** adalah bagian paling lambat yang membatasi kecepatan seluruh sistem.
  - *English:* A **bottleneck** is the slowest part, which limits the speed of the whole system.

---

[Sebelumnya](04-mengingat-satu-bit.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](06-hdd-dan-ssd.md)
