# 23.8 Spectre dan Meltdown

> **Ibaratnya:** Petugas mengambil berkas rahasia sebelum memeriksa izinmu, lalu mengembalikannya. Kamu tidak melihat isinya, tetapi raknya masih terbuka, jadi kamu tahu berkas mana yang diambil.

Dua celah keamanan ini diumumkan pada awal **2018**, dan berasal dari cara CPU menjadi cepat.

## Idenya

1. CPU menebak dan mengerjakan lebih dulu (speculative execution).
2. Tebakan salah, hasilnya dibuang.
3. Tetapi **cache tidak ikut dikembalikan**. Masih ada jejaknya.
4. Dengan mengukur waktu baca, orang bisa tahu data mana yang tadi masuk cache.

Data di cache terbaca cepat, yang tidak ada di cache terbaca lambat. Kebocoran lewat petunjuk seperti waktu ini namanya **side channel**.

|&emsp;&emsp; | Meltdown&emsp;&emsp; | Spectre |
|:---|:---|:---|
| Yang bocor | memori kernel | memori yang seharusnya tidak terbaca, termasuk milik program lain |
| CPU yang kena | terutama Intel | hampir semua CPU modern |

## Penanganannya

- Sistem operasi memisahkan memori kernel lebih ketat.
- Browser membuat pengukur waktunya kurang teliti dan memisahkan situs ke process berbeda.
- CPU baru diperbaiki rancangannya.

Sebagian perbaikan membuat komputer sedikit lebih lambat.

## Pelajarannya

Hasil yang benar belum tentu aman. **Waktu** juga bisa membocorkan rahasia. Karena itu, perbandingan data rahasia sebaiknya memakai method khusus seperti `CryptographicOperations.FixedTimeEquals`.

## Yang perlu diingat

- Yang dibuang hanya hasilnya, jejak di cache masih ada.

## Definisi (untuk interview)

- **Speculative execution** adalah menjalankan instruksi lebih awal sebelum pasti dibutuhkan, lalu membuang hasilnya jika ternyata tidak.
  - *English:* **Speculative execution** is running instructions before it is certain they are needed, then discarding the results if they are not.
- **Side-channel attack** adalah serangan yang memperoleh rahasia dari efek samping sistem, misalnya lamanya akses cache. Spectre dan Meltdown memakai kedua hal ini.
  - *English:* A **side-channel attack** obtains secrets from a system's side effects, such as cache access timing. Spectre and Meltdown rely on both of these.

---

[Sebelumnya](07-cpu-dan-gpu.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](09-mengukur-performa.md)
