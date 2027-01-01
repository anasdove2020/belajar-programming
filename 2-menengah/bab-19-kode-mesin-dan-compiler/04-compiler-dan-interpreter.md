# 19.4 Compiler dan Interpreter

> **Ibaratnya:** Compiler seperti menerjemahkan satu buku sampai selesai, baru dibaca. Interpreter seperti penerjemah di samping pembicara: satu kalimat diucapkan, langsung diterjemahkan.

Ada dua cara menjalankan bahasa pemrograman:

| | Compiler&emsp;&emsp; | Interpreter |
|:---|:---|:---|
| Kapan diterjemahkan | sebelum dijalankan | sambil dijalankan |
| Kecepatan program | biasanya lebih cepat | biasanya lebih lambat |
| Salah ketik nama variable | umumnya ketahuan sebelum jalan | sering baru ketahuan saat baris itu dijalankan |
| Mencoba perubahan kecil | harus diterjemahkan ulang | langsung jalan |

## Kenyataannya sering dicampur

| Bahasa&emsp;&emsp; | Caranya |
|:---|:---|
| C, C++, Rust | umumnya langsung menjadi kode mesin |
| C#, Java | menjadi bahasa tengah dulu, lalu kode mesin saat berjalan (JIT) |
| Python | umumnya menjadi bahasa tengah, lalu dijalankan interpreter |
| JavaScript | interpreter dan JIT dipakai bersama |

Jadi "compiler" atau "interpreter" sebenarnya sifat **alatnya**, bukan sifat bahasanya.

## Yang perlu diingat

- Compiler: terjemahkan dulu, baru jalan.
- Interpreter: terjemahkan sambil jalan.
- C# memakai compiler dua kali, dibahas di [IL dan JIT](05-il-dan-jit.md).

## Definisi (untuk interview)

- **Compiler** menerjemahkan seluruh program sebelum dijalankan.
  - *English:* A **compiler** translates the whole program before it runs.
- **Interpreter** menjalankan program dengan membaca dan mengerjakannya langsung, tanpa menghasilkan file kode mesin lebih dulu.
  - *English:* An **interpreter** runs a program by reading and executing it directly, without first producing a machine code file.

---

[Sebelumnya](03-isi-perut-compiler.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](05-il-dan-jit.md)
