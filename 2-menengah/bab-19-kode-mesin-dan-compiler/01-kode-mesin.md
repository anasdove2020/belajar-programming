# 19.1 Kode Mesin

> **Ibaratnya:** Seperti menu dengan nomor. Kamu cukup bilang "nomor 5, dua porsi". Nomornya adalah makanannya, dan "dua" adalah keterangannya.

**Kode mesin adalah perintah dalam bentuk bit, yang langsung dimengerti CPU.**

## Isi satu perintah

| Bagian&emsp;&emsp; | Artinya&emsp;&emsp; | Di menu tadi |
|:---|:---|:---|
| **Opcode** | apa yang dikerjakan | nomor 5 |
| **Operand** | dengan apa | dua porsi |

Contoh asli di CPU laptop pada umumnya: "isi register `al` dengan 1".

| Byte ke-&emsp;&emsp; | Value&emsp;&emsp; | Bagian |
|:---|:---|:---|
| 1 | `10110000` | opcode: isi register `al` |
| 2 | `00000001` | operand: angka 1 |

Dari mana CPU tahu arti `10110000`? Dari **rangkaiannya**. Pabrik CPU sudah membuat decoder yang mengenali pola itu, mirip decoder di RAM yang mengenali address.

## Setiap jenis CPU punya menunya sendiri

Daftar semua perintah yang dimengerti sebuah CPU namanya **instruction set**. Ada dua yang paling umum:

| Instruction set&emsp;&emsp; | Banyak dipakai di |
|:---|:---|
| **x64** | kebanyakan laptop dan PC Windows |
| **ARM64** | HP, Mac baru, sebagian laptop |

Perintah "isi sebuah register dengan 1" di keduanya:

| CPU&emsp;&emsp; | Kode mesinnya (hex) |
|:---|:---|
| x64 | `B8 01 00 00 00` |
| ARM64 | `20 00 80 52` |

Maksudnya sama, bit-nya berbeda. Seperti nomor 5 di dua restoran: di satu tempat nasi goreng, di tempat lain sate.

Itulah kenapa kode mesin untuk laptop tidak bisa langsung dikerjakan CPU di HP.

## Yang perlu diingat

- Satu perintah = opcode (apa) + operand (dengan apa). Ada juga perintah yang tidak butuh operand.
- Setiap jenis CPU punya instruction set sendiri.

## Definisi (untuk interview)

- **Machine code** adalah instruksi biner yang dijalankan langsung oleh CPU.
  - *English:* **Machine code** is binary instructions executed directly by the CPU.
- **ISA** (*Instruction Set Architecture*) adalah spesifikasi yang menjadi kontrak antara software dan CPU, mencakup instruksi, register, dan cara mengakses memori.
  - *English:* An **ISA** (Instruction Set Architecture) is the specification that forms the contract between software and the CPU, covering instructions, registers, and memory access.

---

[Sebelumnya](../bab-18-cpu-lebih-dalam/03-cpu-cache.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](02-assembly.md)
