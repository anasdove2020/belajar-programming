# 4.5 ALU dan Control Unit

Di dalam CPU ada beberapa bagian, dan masing-masing punya tugas:

| Bagian&emsp;&emsp; | Tugasnya&emsp;&emsp; | Ibaratnya |
|:---|:---|:---|
| **Register** | memegang value | tangan |
| **ALU** | menghitung dan membandingkan | kalkulator |
| **Control unit** | membaca perintah, lalu menyuruh bagian lain | mandor |

ALU singkatan dari *Arithmetic Logic Unit*, artinya bagian untuk hitungan dan logika.

## Cara mereka bekerja sama

Perintahnya: "tambah isi register dengan 2". Isi register sekarang 1.

| Urutan&emsp;&emsp; | Siapa&emsp;&emsp; | Yang dilakukan |
|:---|:---|:---|
| 1 | Control unit | membaca perintah: "oh, ini penjumlahan" |
| 2 | Control unit | mengirim 1 dan 2 ke ALU |
| 3 | ALU | menghitung 1 + 2 = 3 |
| 4 | Register | menerima hasilnya, 3 |

## Kenapa dipisah?

Supaya setiap bagian sederhana. ALU tidak perlu tahu programnya apa. Ia hanya menerima dua angka dan memberi hasil.

## Yang perlu diingat

- ALU menghitung, control unit mengatur, register memegang.

## Definisi (untuk interview)

- **ALU** (*Arithmetic Logic Unit*) adalah bagian CPU yang mengerjakan operasi aritmetika dan logika pada bilangan bulat.
  - *English:* The **ALU** (Arithmetic Logic Unit) is the part of the CPU that performs integer arithmetic and logic operations.
- **Control unit** adalah bagian CPU yang menerjemahkan instruksi dan mengatur kerja bagian lain.
  - *English:* The **control unit** is the part of the CPU that decodes instructions and directs the other parts.

---

[Sebelumnya](04-register.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](06-perintah-juga-bit.md)
