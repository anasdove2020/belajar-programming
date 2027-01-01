# 108. Arsitektur Aplikasi

**Arsitektur** adalah cara membagi kode menjadi bagian besar, dan aturan siapa boleh memakai siapa.

## Tiga lapisan

| Lapisan&emsp;&emsp; | Tugasnya&emsp;&emsp; | Contoh |
|:---|:---|:---|
| Tampilan / API | menerima permintaan, memberi jawaban | `MapGet("/siswa")` |
| Logika bisnis | aturan dan keputusan | "lulus kalau minimal 70" |
| Data | menyimpan dan mengambil | SQL |

```
API  -->  Logika  -->  Data
```

## Kenapa dibagi?

- Mengganti database tidak menyentuh aturan kelulusan.
- Aturan bisa diuji tanpa database.
- Orang baru tahu harus mencari di mana.

## Clean architecture

Logika bisnis diletakkan di **tengah** dan tidak bergantung pada apa pun. Logika menyediakan interface, lalu lapisan data yang mengisinya. Ini huruf D pada [SOLID](94-solid.md).

```
API  -->  Logika  <--  Data
```

## Monolith dan microservices

|&emsp;&emsp; | Monolith&emsp;&emsp; | Microservices |
|:---|:---|:---|
| Bentuk | satu aplikasi | banyak aplikasi kecil |
| Memulai | mudah | sulit |
| Deploy | sekaligus | sendiri-sendiri |
| Kesulitannya | bisa menjadi kusut | jaringan, data tersebar |

## Yang perlu diingat

- Mulai dari monolith yang rapi. Pecah hanya kalau ada alasan yang nyata.

---

[Sebelumnya](107-il-dan-jit.md) | [Daftar isi](daftar-isi.md) | [Berikutnya](109-index-dan-transaction.md)
