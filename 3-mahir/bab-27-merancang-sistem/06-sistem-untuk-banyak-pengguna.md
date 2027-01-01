# 27.6 Sistem untuk Banyak Pengguna

## Dua cara membesarkan

|&emsp;&emsp; | Caranya&emsp;&emsp; | Batasnya |
|:---|:---|:---|
| **Vertical** | komputer lebih kuat | ada batasnya, dan mahal |
| **Horizontal** | komputer lebih banyak | lebih rumit |

## Susunan yang umum

```
pengguna --> load balancer --> server 1 --> cache --> database
                           --> server 2
                           --> server 3
```

**Load balancer** membagi permintaan ke beberapa server.

## Syaratnya: server tidak menyimpan ingatan sendiri

Kalau data login ada di RAM server 1, pengguna yang pindah ke server 2 dianggap belum login. Simpan di tempat bersama, seperti database atau Redis. Ini disebut **stateless**.

## Database biasanya yang pertama penuh

1. Periksa query dan **index** dulu.
2. Tambahkan **cache**.
3. **Replica:** salinan database untuk membaca. Datanya bisa sedikit terlambat.
4. **Sharding:** data dibagi ke beberapa database. Paling rumit, jadi pilihan terakhir.

## CAP

Saat jaringan antar server terputus, sistem harus memilih:

- **Consistency:** menolak menjawab daripada memberi data lama.
- **Availability:** tetap menjawab, walaupun datanya mungkin lama.

Bank cenderung memilih yang pertama. Jumlah like boleh yang kedua.

## Yang perlu diingat

- Jangan merancang untuk sejuta pengguna kalau baru ada seratus.
- Ukur dulu, lalu perbaiki bagian yang paling penuh.

## Definisi (untuk interview)

- **Scalability** adalah kemampuan sistem menangani beban yang bertambah dengan menambah resource.
  - *English:* **Scalability** is a system's ability to handle a growing load by adding resources.
- **Vertical scaling** adalah memperkuat satu server. **Horizontal scaling** adalah menambah jumlah server.
  - *English:* **Vertical scaling** makes a single server more powerful. **Horizontal scaling** adds more servers.
- **Load balancer** adalah komponen yang membagi permintaan ke beberapa server.
  - *English:* A **load balancer** is a component that distributes requests across multiple servers.

---

[Sebelumnya](05-message-queue.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](07-deploy-dan-pemantauan.md)
