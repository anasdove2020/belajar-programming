# 17.3 Adder: Cara Listrik Menjumlahkan

> **Ibaratnya:** Menjumlah bersusun di sekolah. Kalau hasilnya tidak muat, simpan 1 ke kiri.

Menjumlahkan satu bit hanya punya empat kemungkinan:

| A&emsp;&emsp; | B&emsp;&emsp; | A + B&emsp;&emsp; | Simpan&emsp;&emsp; | Hasil |
|:---|:---|:---|:---|:---|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 | 1 |
| 1 | 0 | 1 | 0 | 1 |
| 1 | 1 | 2, ditulis `10` | 1 | 0 |

Sekarang bandingkan dengan gerbang logika:

- Kolom **Hasil** sama persis dengan **XOR**.
- Kolom **Simpan** sama persis dengan **AND**.

Jadi satu XOR dan satu AND sudah bisa menjumlahkan dua bit. Rangkaian ini namanya **half adder**.

## Untuk angka yang lebih besar

Setiap kolom juga harus menerima simpanan dari kanan. Rangkaiannya dilengkapi dan namanya **full adder**. Untuk `int`, ada 32 kolom.

Contoh 3 + 1:

| Kolom&emsp;&emsp; | 4&emsp;&emsp; | 2&emsp;&emsp; | 1 |
|:---|:---|:---|:---|
| Simpanan dari kanan | 1 | 1 | |
| A = 3 | 0 | 1 | 1 |
| B = 1 | 0 | 0 | 1 |
| Hasil = 4 | **1** | **0** | **0** |

## Bagaimana mengurangi?

Tidak perlu rangkaian baru. `5 - 3` sama dengan `5 + (-3)`. Inilah alasan **two's complement** dipakai: satu rangkaian untuk tambah dan kurang.

## Yang perlu diingat

- Menjumlah = gabungan XOR dan AND.
- Adder adalah bagian dari ALU.

## Definisi (untuk interview)

- **Adder** adalah rangkaian digital yang menjumlahkan bilangan biner.
  - *English:* An **adder** is a digital circuit that adds binary numbers.
- **Half adder** menjumlahkan dua bit. **Full adder** menjumlahkan dua bit ditambah carry dari posisi sebelumnya.
  - *English:* A **half adder** adds two bits. A **full adder** adds two bits plus a carry from the previous position.

---

[Sebelumnya](02-gerbang-logika.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](04-mengingat-satu-bit.md)
