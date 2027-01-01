# 4.2 Apa Saja yang Bisa Dikerjakan CPU?

Ternyata hanya sedikit, dan semuanya sederhana:

| Jenis&emsp;&emsp; | Contohnya |
|:---|:---|
| **Menyalin** | ambil value dari RAM, atau simpan value ke RAM |
| **Menghitung** | tambah, kurang, kali, bagi |
| **Membandingkan** | apakah sama? mana yang lebih besar? |
| **Melompat** | lanjut ke perintah di tempat lain |

Tidak ada perintah "putar video" atau "buka browser". Hal besar seperti itu disusun dari sangat banyak perintah kecil.

Seperti **lego**. Baloknya hanya beberapa jenis, tetapi bisa menjadi istana.

## Contoh

```csharp
int b = a + 2;
```

Bagi CPU, satu baris ini menjadi tiga perintah:

| Urutan&emsp;&emsp; | Perintah&emsp;&emsp; | Jenisnya |
|:---|:---|:---|
| 1 | ambil isi `a` dari RAM | menyalin |
| 2 | tambah 2 | menghitung |
| 3 | simpan hasilnya ke `b` di RAM | menyalin |

## Yang perlu diingat

- CPU hanya bisa menyalin, menghitung, membandingkan, dan melompat.
- Semua program disusun dari perintah kecil itu.

## Definisi (untuk interview)

- **Instruksi** (*instruction*) adalah satu perintah dasar yang dapat dijalankan CPU, misalnya memindahkan data, menghitung, membandingkan, atau melompat.
  - *English:* An **instruction** is a single basic command that a CPU can execute, such as moving data, calculating, comparing, or jumping.
- **Instruction set** adalah kumpulan semua instruksi yang dimengerti oleh satu jenis CPU.
  - *English:* An **instruction set** is the complete set of instructions that a type of CPU understands.

---

[Sebelumnya](01-apa-itu-cpu.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](03-clock-dan-ghz.md)
