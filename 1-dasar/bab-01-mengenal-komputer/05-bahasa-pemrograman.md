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

(Di C#, penerjemahannya sebenarnya dua tahap. Itu dibahas nanti di [IL dan JIT](../../2-menengah/bab-17-cpu-lebih-dalam/01-il-dan-jit.md).)

## Yang perlu diingat

- CPU hanya mengerti kode mesin.
- Bahasa pemrograman dibuat supaya **manusia** mudah menulis perintah.
- Compiler menerjemahkannya.

---

[Sebelumnya](04-apa-itu-program.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](06-dari-tombol-power-sampai-program-jalan.md)
