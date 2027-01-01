# 20.8 Fragmentation

> **Ibaratnya:** Parkiran dengan 4 tempat kosong yang terpisah-pisah. Bus yang butuh 4 tempat berjejer tetap tidak bisa parkir.

Di heap, object dibuat dan dibersihkan terus-menerus. Lama-lama tempat kosongnya terpecah.

| Area&emsp;&emsp; | Address&emsp;&emsp; | Status |
|:---|:---|:---|
| 📦 heap | `0x500` | 🟦 dipakai |
| 📦 heap | `0x504` | 🟩 free |
| 📦 heap | `0x508` | 🟦 dipakai |
| 📦 heap | `0x50C` | 🟩 free |

(Satu baris mewakili 4 byte.)

Ada 8 byte free, tetapi object 8 byte **tidak muat**, karena tidak berjejer.

## Cara .NET mengatasinya

Garbage collector bisa **menggeser** object supaya rapat. Namanya **compacting**:

| Area&emsp;&emsp; | Address&emsp;&emsp; | Status |
|:---|:---|:---|
| 📦 heap | `0x500` | 🟦 dipakai |
| 📦 heap | `0x504` | 🟦 dipakai |
| 📦 heap | `0x508` | 🟩 free |
| 📦 heap | `0x50C` | 🟩 free |

Karena object-nya pindah, address di semua variable ikut diperbarui.

Object yang sangat besar (85.000 byte ke atas) biasanya tidak digeser, karena menyalinnya lama. Jadi area itu lebih mudah terpecah.

## Kenapa stack tidak mengalaminya?

Karena stack selalu dibersihkan dari ujung, jadi tidak pernah ada lubang di tengah.

## Yang perlu diingat

- Fragmentation = cukup jumlahnya, tetapi tidak berjejer.

## Definisi (untuk interview)

- **External fragmentation** adalah keadaan ketika memori kosong terpecah menjadi potongan kecil yang tidak berurutan, sehingga permintaan besar bisa gagal.
  - *English:* **External fragmentation** occurs when free memory is split into small, non-contiguous pieces, so a large request may fail.
- **Internal fragmentation** adalah memori yang terbuang di dalam blok yang dialokasikan lebih besar dari kebutuhannya.
  - *English:* **Internal fragmentation** is memory wasted inside an allocated block that is larger than needed.

---

[Sebelumnya](07-access-violation.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](09-gc-generasi.md)
