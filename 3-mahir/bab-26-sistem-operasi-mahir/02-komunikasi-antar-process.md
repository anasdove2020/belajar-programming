# 26.2 Komunikasi Antar Process

> **Ibaratnya:** Dua orang di kantor berbeda. Mereka tidak bisa saling mengambil barang, tetapi bisa mengirim surat atau menelepon.

Setiap process punya memorinya sendiri, jadi tidak bisa saling membaca variable. Kalau perlu bekerja sama, dipakai **IPC** (*Inter-Process Communication*).

| Cara&emsp;&emsp; | Ibaratnya&emsp;&emsp; | Cocok untuk |
|:---|:---|:---|
| **Pipe** | selang: masuk dari satu ujung, keluar di ujung lain | dua program di komputer yang sama |
| **Socket** | telepon | bisa beda komputer |
| **Shared memory** | papan tulis bersama | data besar, sangat cepat |
| **File** | menitip surat | sederhana, tidak perlu cepat |
| **Message queue** | kantor pos | pengirim dan penerima tidak harus siap bersamaan |

## Contoh pipe di terminal

```
dotnet --info | findstr Version
```

Tanda `|` menyambungkan keluaran program pertama ke masukan program kedua.

## Kenapa shared memory paling cepat?

Karena datanya tidak disalin. Page yang sama dipasang di dua process. Tetapi keduanya bisa menulis bersamaan, jadi butuh penjaga seperti `Mutex`, dan **race condition** bisa muncul lagi.

## Kenapa tidak memakai thread saja?

Process terpisah lebih **aman**. Browser memisahkan tab ke beberapa process, supaya satu tab yang rusak tidak mematikan semuanya.

## Yang perlu diingat

- Process terisolasi, jadi harus berbicara lewat jalur khusus.

## Definisi (untuk interview)

- **IPC** (*Inter-Process Communication*) adalah mekanisme bagi process yang terpisah untuk bertukar data, misalnya pipe, socket, dan shared memory.
  - *English:* **IPC** (Inter-Process Communication) is a set of mechanisms that let separate processes exchange data, such as pipes, sockets, and shared memory.

---

[Sebelumnya](01-scheduler-lebih-dalam.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](03-proses-boot-lebih-dalam.md)
