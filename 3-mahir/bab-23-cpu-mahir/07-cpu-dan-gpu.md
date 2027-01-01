# 23.7 CPU dan GPU Lebih Dalam

> **Ibaratnya:** Mobil balap dan kereta barang. Mobil balap cepat membawa satu orang. Kereta lambat berangkat, tetapi membawa ribuan.

|&emsp;&emsp; | CPU&emsp;&emsp; | GPU |
|:---|:---|:---|
| Dirancang untuk | menyelesaikan satu pekerjaan secepatnya | menyelesaikan sebanyak-banyaknya |
| Isi chip | banyak cache dan alat penebak | banyak unit hitung |
| Percabangan | cepat | bisa memperlambat |
| Memori | latency rendah | bandwidth besar |

## Bagaimana GPU bekerja?

Ribuan thread dibagi dalam kelompok, dan satu kelompok mengerjakan **perintah yang sama** bersamaan.

Kalau di dalam kelompok ada `if` dengan jawaban berbeda, kedua cabang harus dikerjakan bergantian. Karena itu GPU kurang cocok untuk kode yang banyak bercabang.

## Ada biaya mengirim

GPU terpisah punya memori sendiri. Data harus dikirim ke sana, lalu hasilnya dikirim kembali. Untuk pekerjaan kecil, mengirimnya lebih lama daripada menghitungnya.

| Pekerjaan&emsp;&emsp; | Cocok di |
|:---|:---|
| mengolah jutaan pixel | GPU |
| melatih AI | GPU |
| membaca file dan aturan bisnis | CPU |
| menjumlah 100 angka | CPU |

## Yang perlu diingat

- CPU: latency. GPU: throughput.
- Pakai GPU kalau datanya besar, seragam, dan bisa dikerjakan bersamaan.

## Definisi (untuk interview)

- **Latency** adalah waktu untuk menyelesaikan satu pekerjaan. **Throughput** adalah jumlah pekerjaan yang selesai per satuan waktu.
  - *English:* **Latency** is the time it takes to complete one task. **Throughput** is the number of tasks completed per unit of time.
- **GPGPU** (*General-Purpose computing on GPU*) adalah pemakaian GPU untuk perhitungan umum di luar grafis.
  - *English:* **GPGPU** (General-Purpose computing on GPU) is the use of a GPU for general computation beyond graphics.

---

[Sebelumnya](06-atomic-dan-memory-ordering.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](08-spectre-dan-meltdown.md)
