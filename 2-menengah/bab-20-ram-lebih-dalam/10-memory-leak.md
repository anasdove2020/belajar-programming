# 20.10 Memory Leak

> **Ibaratnya:** Gudang penuh barang yang tidak dipakai, tetapi petugas kebersihan tidak berani membuangnya, karena namanya masih ada di daftar.

**Memory leak** adalah memori yang tidak dipakai lagi, tetapi tidak pernah free.

## Bukankah ada garbage collector?

Ada. Tetapi ia hanya membersihkan object yang **tidak ditunjuk siapa pun**. Kalau masih ada yang memegang address-nya, object dianggap masih dipakai.

```csharp
static List<int[]> catatan = new List<int[]>();

static void Kerjakan()
{
    int[] data = new int[1000];
    catatan.Add(data);          // tidak pernah dihapus
}
```

Setiap kali `Kerjakan` dipanggil, 4.000 byte lebih tertahan selamanya.

## Penyebab yang paling sering

| Penyebab&emsp;&emsp; | Cara mencegah |
|:---|:---|
| koleksi `static` yang terus bertambah | hapus isinya, atau batasi ukurannya |
| event yang tidak dilepas | pakai `-=` |
| cache tanpa batas | beri batas jumlah dan waktu |

## Tandanya

Pemakaian memori terus naik dan tidak pernah turun, walaupun pekerjaannya sama saja. Program makin lambat, lalu bisa berhenti dengan `OutOfMemoryException`.

## Yang perlu diingat

- Di C#, leak berarti "masih ditunjuk, padahal tidak dipakai".

## Definisi (untuk interview)

- **Memory leak** adalah keadaan ketika memori yang tidak lagi dibutuhkan tidak pernah dibebaskan, sehingga pemakaian memori terus naik. Di bahasa dengan GC, penyebabnya adalah reference yang masih tersimpan.
  - *English:* A **memory leak** occurs when memory that is no longer needed is never freed, so memory usage keeps growing. In garbage-collected languages, it is caused by references that are still being held.

---

[Sebelumnya](09-gc-generasi.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](../bab-21-sistem-operasi/01-kernel-dan-system-call.md)
