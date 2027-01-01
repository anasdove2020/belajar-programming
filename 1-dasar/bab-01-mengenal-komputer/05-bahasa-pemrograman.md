# 1.5 Kenapa Ada Bahasa Pemrograman?

CPU hanya mengerti angka. Misalnya perintah "tambah 1" bisa berbentuk seperti ini:

```
11111110 11000000
```

Menulis program dengan angka seperti itu sangat melelahkan dan mudah salah. Dulu, orang benar-benar melakukannya.

## Asal-usulnya

| Urutan&emsp;&emsp; | Cara menulis&emsp;&emsp; | Contohnya |
|:---|:---|:---|
| 1 | **Kode mesin**: langsung angka | `11111110 11000000` |
| 2 | **Assembly**: angka diganti kata singkat | `inc al` |
| 3 | **Bahasa tingkat tinggi**: mirip bahasa manusia | `a = a + 1;` |

C#, Python, dan Java termasuk nomor 3.

## Siapa yang menerjemahkan?

Kamu menulis C#, padahal CPU hanya mengerti kode mesin. Jadi perlu penerjemah. Namanya **compiler**.

```
kode C#  -->  compiler  -->  kode mesin  -->  CPU
```

Seperti penerjemah yang membantu dua orang dengan bahasa berbeda.

(Di C#, penerjemahannya sebenarnya dua tahap.)

## Mau lebih dalam?

Baca setelah paham bit, RAM, dan CPU:

- [Perintah juga berupa bit](../bab-04-cpu/06-perintah-juga-bit.md)
- [Kode mesin](../../2-menengah/bab-19-kode-mesin-dan-compiler/01-kode-mesin.md)
- [Assembly](../../2-menengah/bab-19-kode-mesin-dan-compiler/02-assembly.md)
- [Isi perut compiler](../../2-menengah/bab-19-kode-mesin-dan-compiler/03-isi-perut-compiler.md)
- [IL dan JIT](../../2-menengah/bab-19-kode-mesin-dan-compiler/05-il-dan-jit.md)

## Yang perlu diingat

- CPU hanya mengerti kode mesin.
- Bahasa pemrograman dibuat supaya **manusia** mudah menulis perintah.
- Compiler menerjemahkannya.

## Definisi (untuk interview)

- **Bahasa pemrograman** (*programming language*) adalah bahasa formal dengan aturan tertentu untuk menulis instruksi bagi komputer.
  - *English:* A **programming language** is a formal language with defined rules for writing instructions for a computer.
- **Kode mesin** (*machine code*) adalah instruksi dalam bentuk biner yang dijalankan langsung oleh CPU.
  - *English:* **Machine code** is binary instructions that the CPU executes directly.
- **Compiler** adalah program yang menerjemahkan source code ke bentuk lain yang lebih rendah, misalnya kode mesin atau kode perantara, sebelum program dijalankan.
  - *English:* A **compiler** is a program that translates source code into a lower-level form, such as machine code or intermediate code, before the program runs.

---

[Sebelumnya](04-apa-itu-program.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](06-dari-tombol-power-sampai-program-jalan.md)
