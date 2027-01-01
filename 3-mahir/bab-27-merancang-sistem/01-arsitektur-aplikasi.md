# 27.1 Arsitektur Aplikasi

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

Logika bisnis diletakkan di **tengah** dan tidak bergantung pada apa pun. Logika menyediakan interface, lalu lapisan data yang mengisinya. Ini huruf D pada [SOLID](../../2-menengah/bab-16-kode-yang-baik/04-solid.md).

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

## Definisi (untuk interview)

- **Software architecture** adalah susunan tingkat tinggi sebuah sistem: komponennya, hubungannya, dan aturan desainnya.
  - *English:* **Software architecture** is the high-level structure of a system: its components, their relationships, and its design rules.
- **Monolith** adalah aplikasi yang di-deploy sebagai satu kesatuan. **Microservices** adalah aplikasi yang dipecah menjadi layanan kecil yang bisa di-deploy sendiri-sendiri.
  - *English:* A **monolith** is an application deployed as a single unit. **Microservices** split an application into small services that can be deployed independently.

---

[Sebelumnya](../bab-26-sistem-operasi-mahir/04-virtual-machine-dan-container.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](02-index-dan-transaction.md)
