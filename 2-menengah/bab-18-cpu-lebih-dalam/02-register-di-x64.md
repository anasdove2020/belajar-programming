# 18.2 Nama Register di x64

> **Ibaratnya:** Satu laci dengan sekat. Kamu bisa memakai seluruh laci, setengahnya, atau satu sekat kecil.

CPU x64 punya 16 register umum. Sebagian namanya: `rax`, `rbx`, `rcx`, `rdx`, lalu `r8` sampai `r15`.

## Satu register, beberapa nama

| Nama&emsp;&emsp; | Ukuran&emsp;&emsp; | Cocok untuk |
|:---|:---|:---|
| `rax` | 8 byte | `long`, address |
| `eax` | 4 byte | `int` |
| `ax` | 2 byte | `short` |
| `al` | 1 byte | `byte` |

Semuanya register **yang sama**. `al` hanyalah 1 byte paling kecil dari `rax`.

```
rax : [ ][ ][ ][ ][ ][ ][ ][ ]
eax :             [ ][ ][ ][ ]
ax  :                   [ ][ ]
al  :                      [ ]
```

## Kenapa namanya aneh?

Karena sejarah. CPU lama berukuran 2 byte memakai `ax`. Saat menjadi 4 byte ditambah **e** (*extended*), lalu saat menjadi 8 byte diganti **r**. Nama lama tetap ada supaya program lama tetap jalan.

## Register dengan tugas khusus

| Nama&emsp;&emsp; | Tugasnya |
|:---|:---|
| `rip` | program counter |
| `rsp` | stack pointer |
| `rbp` | sering dipakai sebagai patokan di stack |

## Yang perlu diingat

- `al`, `ax`, `eax`, `rax` adalah satu register dengan ukuran berbeda.

## Definisi (untuk interview)

- **General-purpose register** adalah register yang bisa dipakai untuk berbagai keperluan, seperti data dan address. Arsitektur x64 dasar punya 16, yaitu `rax`, `rbx`, `rcx`, `rdx`, `rsi`, `rdi`, `rbp`, `rsp`, dan `r8` sampai `r15`.
  - *English:* A **general-purpose register** is a register that can be used for various purposes, such as data and addresses. The base x64 architecture has 16: `rax`, `rbx`, `rcx`, `rdx`, `rsi`, `rdi`, `rbp`, `rsp`, and `r8` through `r15`.

---

[Sebelumnya](01-arti-32-bit-dan-64-bit.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](03-cpu-cache.md)
