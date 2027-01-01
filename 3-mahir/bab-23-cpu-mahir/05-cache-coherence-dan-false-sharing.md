# 23.5 Cache Coherence dan False Sharing

> **Ibaratnya:** Dua orang punya fotokopi jadwal yang sama. Kalau satu orang mengubah jadwalnya, fotokopi orang lain harus dibuang.

Setiap core punya cache sendiri. Bagaimana kalau dua core menyimpan data yang sama, lalu satu mengubahnya?

## Cache coherence

CPU punya aturan supaya isinya tetap sejalan. Salah satu yang terkenal adalah **MESI**, dari empat keadaan cache line:

| Keadaan&emsp;&emsp; | Artinya |
|:---|:---|
| **M**odified | hanya ada di sini, dan sudah diubah |
| **E**xclusive | hanya ada di sini, belum diubah |
| **S**hared | ada di beberapa core |
| **I**nvalid | sudah tidak berlaku |

Sebelum menulis, sebuah core membuat salinan di core lain menjadi **Invalid**. Core lain harus mengambil ulang.

## False sharing

Yang diatur adalah satu **cache line** (64 byte), bukan satu variable.

```csharp
int[] hitung = new int[2];
// thread A terus mengubah hitung[0]
// thread B terus mengubah hitung[1]
```

Mereka tidak berbagi data, tetapi kedua angka biasanya ada di cache line yang sama. Jadi kedua core terus saling membatalkan. Hasilnya benar, tetapi lambat.

**Solusinya:** setiap thread menghitung di variable lokalnya sendiri, lalu digabung di akhir.

## Yang perlu diingat

- Cache antar core dijaga supaya sejalan, dan itu butuh waktu.
- Data berbeda di cache line yang sama tetap bisa saling mengganggu.

## Definisi (untuk interview)

- **Cache coherence** adalah jaminan bahwa semua core melihat nilai yang konsisten untuk satu lokasi memori, walaupun masing-masing punya cache sendiri. Contoh protokolnya MESI.
  - *English:* **Cache coherence** is the guarantee that all cores see a consistent value for a memory location, even though each has its own cache. MESI is an example protocol.
- **False sharing** adalah penurunan kecepatan karena beberapa core mengubah data berbeda yang berada di cache line yang sama.
  - *English:* **False sharing** is a slowdown caused by several cores modifying different data that sits on the same cache line.

---

[Sebelumnya](04-simd.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](06-atomic-dan-memory-ordering.md)
