# 24.3 Optimasi Compiler

> **Ibaratnya:** Kamu menulis "jalan 2 langkah, lalu 3 langkah lagi". Teman yang cerdas langsung berjalan 5 langkah.

Compiler boleh mengubah kodemu, asalkan **hasilnya tetap sama**.

## Bukti asli dari .NET

```csharp
static int Tetap()
{
    int a = 2;
    int b = 3;
    return a * b + 1;
}
```

Hasilnya dengan optimasi:

```
mov   eax, 7
ret
```

Tidak ada `a`, tidak ada `b`, tidak ada perkalian. Semuanya sudah dihitung compiler. Namanya **constant folding**.

## Yang sering dilakukan

| Nama&emsp;&emsp; | Artinya |
|:---|:---|
| **Constant folding** | menghitung angka tetap lebih dulu |
| **Dead code elimination** | membuang kode yang tidak berpengaruh |
| **Inlining** | menempelkan isi method kecil ke pemanggilnya |
| **Register allocation** | memilih variable mana yang tinggal di register |
| **Loop hoisting** | memindahkan hitungan yang sama ke luar perulangan |
| **Bounds check elimination** | membuang pemeriksaan index yang pasti aman |

## Debug dan Release

|&emsp;&emsp; | Debug&emsp;&emsp; | Release |
|:---|:---|:---|
| Optimasi | sangat sedikit | penuh |
| Mudah diikuti debugger | ya | sulit |
| Dipakai untuk | mencari kesalahan | pengguna, dan mengukur kecepatan |

Jadi jangan mengukur kecepatan di mode Debug.

## Jebakan saat mengukur

Kalau hasil hitunganmu tidak dipakai, compiler boleh membuangnya. Kamu lalu mengukur kode yang kosong. BenchmarkDotNet membantu mencegah ini.

## Yang perlu diingat

- Tulis kode yang jelas. Optimasi kecil biasanya urusan compiler.

## Definisi (untuk interview)

- **Compiler optimization** adalah perubahan kode oleh compiler supaya lebih cepat atau kecil, tanpa mengubah hasil yang terlihat.
  - *English:* **Compiler optimization** is the transformation of code by the compiler to make it faster or smaller without changing its observable behavior.
- **Inlining** adalah mengganti pemanggilan method dengan isi method-nya. **Dead code elimination** adalah menghapus kode yang hasilnya tidak dipakai. **Constant folding** adalah menghitung nilai tetap saat kompilasi.
  - *English:* **Inlining** replaces a method call with the method's body. **Dead code elimination** removes code whose result is never used. **Constant folding** computes constant values at compile time.

---

[Sebelumnya](02-calling-convention.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](04-membuat-penerjemah-sendiri.md)
