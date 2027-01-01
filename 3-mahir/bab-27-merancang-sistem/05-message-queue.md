# 27.5 Message Queue

**Message queue** adalah antrean pesan di antara dua program. Pengirim menaruh pesan, lalu penerima mengambilnya saat siap.

```
Toko  -- "pesanan 1" -->  [ antrean ]  -->  Pengirim email
```

## Kenapa perlu?

Tanpa antrean, toko harus menunggu email terkirim. Kalau layanan email mati, pesanan ikut gagal.

Dengan antrean:

- Toko langsung selesai.
- Layanan email mati? Pesannya menunggu.
- Pesanan melonjak? Antrean memanjang, tetapi tidak ada yang rusak.

## Istilahnya

| Istilah&emsp;&emsp; | Artinya |
|:---|:---|
| Producer | yang mengirim |
| Consumer | yang mengambil |
| Ack | "sudah selesai kukerjakan, boleh dihapus" |
| Dead letter queue | tempat pesan yang gagal terus |

Contoh programnya: RabbitMQ, Azure Service Bus, Kafka.

## Hati-hati: pesan bisa datang dua kali

Consumer selesai bekerja, lalu mati sebelum mengirim ack. Pesannya dikirim lagi.

Jadi buat pekerjaan yang aman kalau diulang, disebut **idempotent**. Misalnya catat id pesan yang sudah dikerjakan, dan lewati kalau muncul lagi.

## Yang perlu diingat

- Cocok untuk pekerjaan yang tidak perlu selesai saat itu juga.
- Tidak cocok kalau pengguna perlu jawabannya langsung.

## Definisi (untuk interview)

- **Message queue** adalah perantara yang menyimpan pesan dari pengirim (*producer*) sampai diproses penerima (*consumer*), sehingga keduanya bekerja secara asynchronous.
  - *English:* A **message queue** is an intermediary that stores messages from a producer until a consumer processes them, so the two can work asynchronously.
- **Idempotent** adalah sifat operasi yang hasil akhirnya sama walaupun dijalankan lebih dari sekali.
  - *English:* An **idempotent** operation has the same final effect even if it is run more than once.

---

[Sebelumnya](04-keamanan.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](06-sistem-untuk-banyak-pengguna.md)
