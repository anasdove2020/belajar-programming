# 19.2 Assembly

> **Ibaratnya:** Nomor telepon sulit dihafal, jadi kita menyimpannya dengan nama. Assembly memberi nama pada kode mesin.

**Assembly adalah kode mesin yang ditulis dengan kata singkat.** Umumnya satu baris assembly menjadi satu perintah CPU.

| Kode mesin (hex)&emsp;&emsp; | Assembly&emsp;&emsp; | Artinya |
|:---|:---|:---|
| `B0 01` | `mov al, 1` | isi `al` dengan 1 |
| `FE C0` | `inc al` | tambah 1 ke `al` |

Penerjemah assembly ke kode mesin namanya **assembler**.

## Kata yang paling sering muncul

| Assembly&emsp;&emsp; | Dari kata&emsp;&emsp; | Artinya |
|:---|:---|:---|
| `mov` | move | salin |
| `add` | add | tambah |
| `sub` | subtract | kurangi |
| `cmp` | compare | bandingkan |
| `je` | jump if equal | lompat kalau sama |
| `call` | call | jalankan method |
| `ret` | return | kembali dari method |

Lihat, semuanya hanya menyalin, menghitung, membandingkan, dan melompat.

## Contoh asli dari C#

```csharp
public static int Tambah(int a)
{
    return a + 2;
}
```

Ini sebagian assembly yang dibuat .NET untuk method itu, tanpa optimasi:

```
mov   eax, dword ptr [rbp+0x10]
add   eax, 2
mov   dword ptr [rbp-0x04], eax
```

| Baris&emsp;&emsp; | Artinya |
|:---|:---|
| 1 | ambil `a` dari stack ke register `eax` |
| 2 | tambah 2 |
| 3 | simpan hasilnya ke stack |

**Ambil, kerjakan, simpan.** Sama persis dengan yang dipelajari di bab CPU.

Cara membacanya:

- `eax` adalah nama register berukuran 4 byte, pas untuk satu `int`.
- Tanda `[ ]` artinya "isi memori di address ini".
- `rbp` adalah register yang menyimpan address patokan di stack.
- `dword ptr` artinya "sebanyak 4 byte".

## Apakah programmer C# perlu menulis assembly?

Hampir tidak pernah. Tetapi bisa membacanya sedikit membantu kamu tahu apa yang sebenarnya terjadi.

## Yang perlu diingat

- Assembly = kode mesin yang bisa dibaca manusia.
- Setiap instruction set punya assembly sendiri.

## Definisi (untuk interview)

- **Assembly language** adalah bahasa pemrograman tingkat rendah yang instruksinya berpadanan hampir satu-satu dengan kode mesin.
  - *English:* **Assembly language** is a low-level programming language whose instructions correspond almost one-to-one with machine code.
- **Assembler** adalah program yang menerjemahkan assembly menjadi kode mesin.
  - *English:* An **assembler** is a program that translates assembly language into machine code.

---

[Sebelumnya](01-kode-mesin.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](03-isi-perut-compiler.md)
