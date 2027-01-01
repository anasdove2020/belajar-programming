# 20.1 Sel Memori dan Refresh

> **Ibaratnya:** Ember bocor. Ember penuh berarti 1, ember kosong berarti 0. Karena bocor, airnya harus terus ditambah.

Satu bit di RAM disimpan di satu **sel**. Isinya hanya dua bagian:

| Bagian&emsp;&emsp; | Tugasnya&emsp;&emsp; | Ibaratnya |
|:---|:---|:---|
| Kapasitor | menyimpan muatan listrik | ember |
| Transistor | membuka atau menutup jalan | keran |

## Masalah 1: bocor

Muatannya berkurang sendiri. Jadi setiap sel harus dibaca lalu **ditulis ulang**, umumnya paling lambat setiap **64 milidetik**. Namanya **refresh**.

Dari situ namanya **DRAM**: *Dynamic* RAM, karena harus terus disegarkan.

## Masalah 2: membaca menghabiskan isinya

Untuk mengetahui isinya, muatannya dialirkan keluar, jadi embernya kosong. Setelah dibaca, chip langsung mengisinya kembali. Ini terjadi otomatis, dan bagi program isinya tetap ada.

## Kenapa tetap dipakai?

Karena sangat kecil dan murah. Satu bit cukup satu transistor, jadi miliaran bit muat di satu chip.

## Yang perlu diingat

- 1 bit = 1 kapasitor + 1 transistor.
- Tanpa listrik tidak ada refresh, jadi isinya hilang.

## Definisi (untuk interview)

- **Memory cell** pada DRAM adalah satu kapasitor dan satu transistor yang menyimpan satu bit sebagai muatan listrik.
  - *English:* A DRAM **memory cell** is one capacitor and one transistor that store a single bit as an electric charge.
- **Memory refresh** adalah proses membaca dan menulis ulang isi DRAM secara berkala, karena muatan kapasitornya bocor.
  - *English:* **Memory refresh** is the process of periodically reading and rewriting DRAM contents, because the charge in the capacitors leaks.

---

[Sebelumnya](../bab-19-kode-mesin-dan-compiler/06-dari-kode-sampai-exe.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](02-dram-dan-sram.md)
