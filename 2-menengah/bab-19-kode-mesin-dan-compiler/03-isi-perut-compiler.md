# 19.3 Isi Perut Compiler

> **Ibaratnya:** Seperti penerjemah buku. Ia mengenali kata, memahami susunan kalimat, memeriksa apakah maknanya masuk akal, lalu menulisnya dalam bahasa lain.

Bagaimana compiler mengerti tulisan ini?

```csharp
a = a + 1;
```

Bagi komputer, itu awalnya hanya deretan huruf. Compiler mengolahnya dalam empat tahap.

## Tahap 1: memotong menjadi kata

| Potongan&emsp;&emsp; | Jenisnya |
|:---|:---|
| `a` | nama |
| `=` | tanda simpan |
| `a` | nama |
| `+` | tanda tambah |
| `1` | angka |
| `;` | akhir perintah |

Setiap potongan namanya **token**.

## Tahap 2: memahami susunannya

Token disusun menjadi pohon, supaya jelas mana yang dikerjakan dulu:

```
      =
     / \
    a   +
       / \
      a   1
```

Dibaca dari bawah: hitung `a + 1` dulu, lalu simpan ke `a`. Namanya **syntax tree**.

## Tahap 3: memeriksa maknanya

- Apakah `a` sudah dibuat?
- Apakah tipenya boleh ditambah dengan 1?

Untuk menjawabnya, compiler memegang sebuah daftar. Setiap kali ada nama baru, namanya dicatat, seperti petugas bioskop mencatat siapa duduk di kursi mana. Daftar ini disebut **symbol table**.

| Nama&emsp;&emsp; | Tipe&emsp;&emsp; | Tempatnya |
|:---|:---|:---|
| `a` | `int` | byte ke-0 |
| `b` | `int` | byte ke-4 |

Yang dicatat adalah **jaraknya** dari awal tempat milik method, bukan address pastinya. Address pasti baru diketahui saat program berjalan, dari stack pointer.

(Di C#, pekerjaan ini dibagi dua: compiler C# mencatat nama dan tipenya, lalu JIT menentukan tempatnya.)

## Tahap 4: membuat hasilnya

Pohon tadi diubah menjadi perintah. Di C#, hasilnya belum kode mesin, tetapi **IL**. Lihat [IL dan JIT](05-il-dan-jit.md).

## Dari sini asal pesan error

| Kode&emsp;&emsp; | Ketahuan di tahap&emsp;&emsp; | Pesannya |
|:---|:---|:---|
| `int a = 1` (tanpa `;`) | 2, susunannya salah | `CS1002: ; expected` |
| `a = b + 1;` (`b` belum dibuat) | 3, maknanya salah | `CS0103: The name 'b' does not exist in the current context` |
| `int a = "halo";` | 3, tipenya tidak cocok | `CS0029: Cannot implicitly convert type 'string' to 'int'` |

Kalau ada error, program tidak dibuat.

Compiler **tidak** bisa tahu maksudmu. Kalau kamu menulis `+` padahal maksudnya `-`, susunannya tetap benar, jadi tidak ada error.

## Compiler itu sendiri apa?

Sebuah program juga. Compiler C# bahkan ditulis dengan C#.

Lalu siapa yang menerjemahkan compiler yang pertama? Yang paling awal ditulis dengan cara yang lebih rendah, seperti kode mesin. Setelah ada satu compiler, ia dipakai untuk membuat compiler berikutnya yang lebih bagus.

## Yang perlu diingat

- Potong, susun, periksa, lalu buat hasilnya.
- Compiler memeriksa aturan, bukan maksudmu.

## Definisi (untuk interview)

- **Lexical analysis** adalah tahap compiler yang memotong source code menjadi token.
  - *English:* **Lexical analysis** is the compiler stage that splits source code into tokens.
- **Parsing** (*syntax analysis*) adalah tahap menyusun token menjadi pohon sintaks (*abstract syntax tree*).
  - *English:* **Parsing** (syntax analysis) is the stage that arranges tokens into an abstract syntax tree.
- **Semantic analysis** adalah tahap memeriksa makna, misalnya kecocokan tipe. Setelah itu kode hasil dibuat (*code generation*).
  - *English:* **Semantic analysis** is the stage that checks meaning, such as type compatibility. After that, the output code is produced (code generation).
- **Symbol table** adalah struktur data milik compiler yang mencatat setiap nama di kode beserta informasinya, misalnya tipe dan scope-nya.
  - *English:* A **symbol table** is a data structure used by the compiler to record each name in the code along with its information, such as its type and scope.

---

[Sebelumnya](02-assembly.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](04-compiler-dan-interpreter.md)
