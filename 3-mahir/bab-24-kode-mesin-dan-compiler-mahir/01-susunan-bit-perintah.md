# 24.1 Susunan Bit Sebuah Perintah

> **Ibaratnya:** Nomor telepon. Ada kode negara, kode area, lalu nomornya. Setiap bagian punya arti.

Mari kita bedah `add eax, 2`. Kode mesinnya di x64: `83 C0 02`.

| Byte&emsp;&emsp; | Biner&emsp;&emsp; | Artinya |
|:---|:---|:---|
| `83` | `10000011` | opcode: hitungan dengan angka 1 byte |
| `C0` | `11000000` | jenis hitungan dan register yang dipakai |
| `02` | `00000010` | angka 2 |

Byte kedua dipecah lagi. Namanya **ModR/M**:

| Bit&emsp;&emsp; | Isi&emsp;&emsp; | Artinya |
|:---|:---|:---|
| 2 bit pertama | `11` | tujuannya register, bukan memori |
| 3 bit berikutnya | `000` | hitungannya: add |
| 3 bit terakhir | `000` | registernya: `eax` |

Kalau tiga bit tengah diganti `101`, menjadi **sub**. Hasilnya `83 E8 02` = `sub eax, 2`.

## Versi 8 byte

`add rax, 2` ditulis `48 83 C0 02`. Byte `48` di depan adalah **awalan** yang berarti "pakai ukuran 8 byte".

## Panjang perintahnya

|&emsp;&emsp; | x64&emsp;&emsp; | ARM64 |
|:---|:---|:---|
| Panjang satu perintah | 1 sampai 15 byte | selalu 4 byte |
| Keuntungannya | kode bisa lebih ringkas | mudah dibaca CPU |
| Kesulitannya | CPU harus mencari batas setiap perintah | angka besar butuh beberapa perintah |

Gaya x64 disebut **CISC**, gaya ARM disebut **RISC**. Di dalamnya, CPU x64 modern memecah perintahnya menjadi perintah yang lebih kecil bernama **micro-op**.

## Yang perlu diingat

- Setiap kelompok bit dalam perintah punya arti.
- x64 panjangnya berubah-ubah, ARM64 tetap.

## Definisi (untuk interview)

- **Instruction encoding** adalah cara menyusun opcode dan operand menjadi pola bit.
  - *English:* **Instruction encoding** is the way opcodes and operands are arranged into bit patterns.
- **CISC** adalah rancangan dengan banyak instruksi yang bisa kompleks, umumnya berpanjang berubah-ubah (misalnya x64). **RISC** adalah rancangan dengan instruksi sederhana, umumnya berpanjang tetap (misalnya ARM64).
  - *English:* **CISC** is a design with many, possibly complex instructions, usually of variable length (such as x64). **RISC** is a design with simple instructions, usually of fixed length (such as ARM64).

---

[Sebelumnya](../bab-23-cpu-mahir/09-mengukur-performa.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](02-calling-convention.md)
