# 3.1 RAM dan Memory Location

**RAM adalah tempat komputer menaruh yang sedang dipakai.** Seperti meja kerja di dapur.

## Bayangkan deretan loker

Ada deretan loker yang sangat panjang. Setiap loker punya nomor, dan di dalamnya ada isi.

| Loker&emsp;&emsp; | Nama aslinya |
|:---|:---|
| satu loker | **memory location** |
| nomor lokernya | **address** |
| isinya | **value** |

Setiap memory location muat tepat **1 byte**, yaitu 8 bit.

| Address&emsp;&emsp; | Value |
|:---|:---|
| `0x100` | `00000101` |
| `0x101` | `01000001` |
| `0x102` | `00000000` |

**Jangan tertukar:** address adalah *di mana*, value adalah *apa isinya*.

## Hanya dua hal yang bisa dilakukan

| Pekerjaan&emsp;&emsp; | Artinya |
|:---|:---|
| Baca | "apa isi `0x100`?" Isinya tetap ada setelah dibaca |
| Tulis | "simpan 3 ke `0x100`." Isi lamanya **hilang**, diganti yang baru |

RAM tidak bisa menghitung. Itu tugas CPU.

## Apakah ada yang kosong?

Tidak ada. Setiap bit pasti 0 atau 1, jadi setiap memory location selalu ada isinya.

Kalau belum kita isi, isinya sisa lama yang tidak bisa ditebak. Namanya **garbage value**.

## Ukuran RAM

RAM 8 GB punya lebih dari 8 miliar memory location.

Saat listrik mati, semua isinya hilang.

## Yang perlu diingat

- 1 memory location = 1 byte.
- Address = posisi, value = isi.
- RAM hanya menyimpan, tidak menghitung.

## Definisi (untuk interview)

- **RAM** (*Random Access Memory*) adalah memori utama yang bersifat volatile, tempat data dan instruksi yang sedang dipakai CPU. Disebut *random access* karena setiap address bisa diakses langsung, tanpa harus membaca berurutan dari awal.
  - *English:* **RAM** (Random Access Memory) is volatile main memory that holds the data and instructions the CPU is currently using. It is called random access because any address can be accessed directly, without reading sequentially from the start.
- **Memory address** adalah angka yang menunjukkan lokasi tertentu di memori.
  - *English:* A **memory address** is a number that identifies a specific location in memory.
- **Memory read** adalah operasi ketika CPU mengirim address ke memori, lalu memori mengirim salinan data di address itu. Data aslinya tidak berubah.
  - *English:* A **memory read** is an operation in which the CPU sends an address to memory, and the memory returns a copy of the data at that address. The original data does not change.
- **Memory write** adalah operasi ketika CPU mengirim address dan data ke memori, lalu memori menyimpan data itu di sana dan menimpa isi lamanya.
  - *English:* A **memory write** is an operation in which the CPU sends an address and data to memory, and the memory stores the data there, overwriting the old contents.

---

[Sebelumnya](../bab-02-angka/05-satuan-ukuran.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](02-kabel-alamat-dan-decoder.md)
