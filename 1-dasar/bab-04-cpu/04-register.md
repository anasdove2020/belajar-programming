# 4.4 Register

Koki mengambil telur dari meja. Saat telurnya sedang dikocok, telur itu ada di mana? Di **tangan** koki, bukan di meja.

CPU juga punya "tangan". Namanya **register**: tempat kecil di dalam CPU untuk memegang value yang **sedang dikerjakan**.

|&emsp;&emsp; | RAM&emsp;&emsp; | Register |
|:---|:---|:---|
| Letaknya | di luar CPU | di dalam CPU |
| Jumlahnya | miliaran byte | sedikit sekali |
| Kecepatannya | lebih lambat | paling cepat |
| Disebut dengan | address, seperti `0x100` | nama, seperti `eax` |

## Contoh: `int b = a + 2;` dengan `a` = 1

| Langkah&emsp;&emsp; | Yang dikerjakan CPU&emsp;&emsp; | Register&emsp;&emsp; | `a` di RAM&emsp;&emsp; | `b` di RAM |
|:---|:---|:---|:---|:---|
| 0 | belum mulai | belum diisi | 1 | belum diisi |
| 1 | ambil `a` ke register | **1** | 1 | belum diisi |
| 2 | tambah 2 | **3** | 1 | belum diisi |
| 3 | simpan ke `b` | 3 | 1 | **3** |

Di langkah 2, yang berubah hanya register. RAM baru berubah di langkah 3.

## Kenapa tidak semuanya disimpan di register?

Karena tempatnya sangat sedikit. Tangan koki hanya dua. Bahan yang lain tetap harus di meja.

## Yang perlu diingat

- Register = tangan CPU, tempat sementara.
- Ambil dari RAM, kerjakan di register, simpan lagi ke RAM.

## Definisi (untuk interview)

- **Register** adalah tempat penyimpanan berukuran kecil dan sangat cepat di dalam CPU, yang menampung data, address, atau status yang sedang diproses.
  - *English:* A **register** is a small, very fast storage location inside the CPU that holds the data, addresses, or status being processed.

---

[Sebelumnya](03-clock-dan-ghz.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](05-alu-dan-control-unit.md)
