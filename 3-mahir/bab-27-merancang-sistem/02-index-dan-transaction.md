# 27.2 Index dan Transaction

## Index: mencari lebih cepat

Tanpa index, database memeriksa semua baris: O(n). Dengan index, seperti indeks di belakang buku: O(log n).

```sql
CREATE INDEX ix_siswa_nama ON siswa (nama);
```

Di dalamnya biasanya ada **B-tree**, yaitu tree yang setiap node-nya punya banyak anak, sehingga pendek dan sedikit membaca disk.

**Kenapa tidak semua kolom diberi index?** Setiap `INSERT`, `UPDATE`, dan `DELETE` harus memperbarui index juga. Jadi menulis menjadi lebih lambat, dan butuh tempat tambahan.

## Transaction: semua atau tidak sama sekali

Memindahkan uang butuh dua perintah. Kalau listrik mati di tengahnya, uangnya hilang.

```sql
BEGIN TRANSACTION;
UPDATE rekening SET saldo = saldo - 100 WHERE id = 1;
UPDATE rekening SET saldo = saldo + 100 WHERE id = 2;
COMMIT;
```

Sebelum `COMMIT`, semuanya masih bisa dibatalkan dengan `ROLLBACK`.

## ACID

| Huruf&emsp;&emsp; | Artinya |
|:---|:---|
| Atomicity | semua berhasil atau semua batal |
| Consistency | aturan data selalu dipenuhi |
| Isolation | transaksi yang bersamaan tidak saling mengacaukan |
| Durability | setelah `COMMIT`, data tidak hilang |

## Masalah N+1

Mengambil 100 siswa dengan 1 query, lalu nilai setiap siswa dengan 100 query lagi. Gantinya: satu query dengan `JOIN`.

## Yang perlu diingat

- Beri index pada kolom yang sering dicari.
- Buat transaction sesingkat mungkin, karena bisa menahan yang lain.

## Definisi (untuk interview)

- **Index** adalah struktur data tambahan, umumnya B-tree, yang mempercepat pencarian baris dengan biaya ruang dan penulisan yang lebih lambat.
  - *English:* An **index** is an additional data structure, usually a B-tree, that speeds up row lookups at the cost of extra space and slower writes.
- **Transaction** adalah sekumpulan operasi yang diperlakukan sebagai satu kesatuan: semuanya berhasil atau semuanya dibatalkan.
  - *English:* A **transaction** is a group of operations treated as a single unit: either all succeed or all are rolled back.
- **ACID** adalah sifat transaction: *Atomicity*, *Consistency*, *Isolation*, *Durability*.
  - *English:* **ACID** stands for the properties of a transaction: Atomicity, Consistency, Isolation, and Durability.

---

[Sebelumnya](01-arsitektur-aplikasi.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](03-caching.md)
