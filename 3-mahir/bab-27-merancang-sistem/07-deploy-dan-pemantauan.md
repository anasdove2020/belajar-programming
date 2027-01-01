# 27.7 Deploy, CI/CD, dan Pemantauan

**Deploy** artinya memasang aplikasi di server supaya bisa dipakai orang.

```
dotnet publish -c Release
```

## Container

Masalah klasik: "di komputerku jalan, di server tidak". **Container** membungkus aplikasi beserta semua yang dibutuhkannya. Program yang terkenal adalah **Docker**.

## CI/CD

|&emsp;&emsp; | Artinya |
|:---|:---|
| **CI** (Continuous Integration) | setiap perubahan otomatis di-build dan diuji |
| **CD** (Continuous Delivery / Deployment) | yang lolos siap dipasang, atau langsung dipasang |

```
git push  -->  build  -->  test  -->  deploy
```

Kalau test gagal, prosesnya berhenti dan pengguna tidak terkena.

## Memasang tanpa mengganggu

- **Rolling:** server diganti satu per satu.
- **Blue-green:** versi baru disiapkan di samping yang lama, lalu dipindah.
- **Canary:** diberikan ke sebagian kecil pengguna dulu.

Selalu siapkan cara **kembali ke versi lama**.

## Memantau

| Jenis&emsp;&emsp; | Menjawab |
|:---|:---|
| Log | apa yang terjadi? |
| Metric | seberapa banyak, seberapa cepat? |
| Trace | satu permintaan melewati mana saja, dan lambat di mana? |

Buat **alert**, supaya kamu tahu ada masalah sebelum pengguna mengeluh.

## Yang perlu diingat

- Pekerjaan belum selesai saat kode ditulis, tetapi saat berjalan baik di tangan pengguna.
- Jangan menulis password atau data pribadi di log.

## Definisi (untuk interview)

- **Continuous Integration** (CI) adalah praktik sering menggabungkan kode, dengan build dan test otomatis.
  - *English:* **Continuous Integration** (CI) is the practice of merging code frequently, with automated builds and tests.
- **Continuous Delivery** (CD) adalah praktik menjaga kode selalu siap dirilis lewat proses otomatis. **Continuous Deployment** merilisnya ke pengguna secara otomatis.
  - *English:* **Continuous Delivery** (CD) is the practice of keeping code always ready to release through an automated process. **Continuous Deployment** releases it to users automatically.
- **Observability** adalah kemampuan memahami keadaan dalam sistem dari data keluarannya: log, metrics, dan traces.
  - *English:* **Observability** is the ability to understand a system's internal state from its outputs: logs, metrics, and traces.

---

[Sebelumnya](06-sistem-untuk-banyak-pengguna.md) | [Daftar isi](../../daftar-isi.md)
