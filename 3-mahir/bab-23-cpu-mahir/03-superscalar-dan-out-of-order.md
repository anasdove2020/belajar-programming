# 23.3 Superscalar dan Out-of-Order

> **Ibaratnya:** Dapur dengan beberapa koki. Sambil menunggu air mendidih, mereka memotong sayur dulu. Urutan kerjanya ditukar, tetapi hidangannya tetap benar.

## Superscalar

Satu core punya **beberapa** ALU dan jalur kerja, jadi beberapa perintah bisa selesai dalam satu detak.

Syaratnya, perintah itu tidak saling menunggu:

```csharp
int a = x + 1;
int b = y + 2;     // tidak butuh a, bisa bersamaan
int c = a + b;     // harus menunggu keduanya
```

## Out-of-order

Kalau satu perintah harus menunggu RAM, CPU mengerjakan perintah setelahnya yang sudah siap.

| Urutan di kode&emsp;&emsp; | Siap?&emsp;&emsp; | Dikerjakan |
|:---|:---|:---|
| 1. ambil `a` dari RAM | menunggu lama | pertama, selesai terakhir |
| 2. `c = a + 1` | butuh `a` | menunggu |
| 3. `d = e + 2` | siap | **langsung** |

Hasilnya kemudian **disahkan sesuai urutan asli**. Jadi bagi programmu, semuanya tampak berurutan.

## Speculative execution

Setelah menebak arah `if`, CPU langsung mengerjakan isinya **sebelum tahu** tebakannya benar. Kalau salah, hasilnya dibuang.

## Yang perlu diingat

- CPU boleh menukar urutan kerja, asal hasil akhirnya sama.
- Jaminan ini berlaku untuk thread itu sendiri. Thread lain bisa melihat urutan berbeda, dibahas di [Atomic dan Memory Ordering](06-atomic-dan-memory-ordering.md).

## Definisi (untuk interview)

- **Superscalar** adalah rancangan CPU yang dapat memulai lebih dari satu instruksi per siklus clock.
  - *English:* A **superscalar** CPU can start more than one instruction per clock cycle.
- **Out-of-order execution** adalah menjalankan instruksi menurut kesiapan datanya, bukan urutan program, dengan hasil akhir tetap seperti urutan aslinya.
  - *English:* **Out-of-order execution** runs instructions when their data is ready rather than in program order, while keeping the final result the same as in the original order.

---

[Sebelumnya](02-branch-prediction.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](04-simd.md)
