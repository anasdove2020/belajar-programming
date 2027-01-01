# 1.7 Jenis-Jenis Software

> **Ibaratnya:** Di sebuah gedung ada pengelola, teknisi, dan penyewa. Semuanya bekerja, tetapi tugasnya berbeda.

| Jenis&emsp;&emsp; | Tugasnya&emsp;&emsp; | Contoh&emsp;&emsp; | Ibaratnya |
|:---|:---|:---|:---|
| **Firmware** | menyalakan dan menyiapkan hardware | UEFI | penjaga yang membuka gedung |
| **Sistem operasi** | mengatur semua program | Windows, Linux, Android | pengelola gedung |
| **Driver** | menerjemahkan perintah untuk satu alat | driver printer | teknisi khusus |
| **Aplikasi** | dipakai langsung oleh orang | browser, game | penyewa |

## Urutannya dari bawah ke atas

```
aplikasi
sistem operasi dan driver
firmware
hardware
```

Saat kamu menekan "Print" di aplikasi, permintaannya turun: aplikasi meminta ke sistem operasi, sistem operasi memakai driver printer, lalu printernya bekerja.

**Kenapa bertingkat?** Supaya pembuat aplikasi tidak perlu tahu cara kerja setiap merek printer.

## Yang perlu diingat

- Aplikasi meminta bantuan sistem operasi, bukan langsung ke hardware.

## Definisi (untuk interview)

- **System software** adalah software yang mengelola hardware dan menjadi dasar bagi program lain, misalnya sistem operasi dan driver.
  - *English:* **System software** is software that manages the hardware and provides a foundation for other programs, such as operating systems and drivers.
- **Application software** (aplikasi) adalah software yang membantu pengguna mengerjakan tugas tertentu.
  - *English:* **Application software** is software that helps users perform specific tasks.
- **Driver** adalah software yang memungkinkan sistem operasi berkomunikasi dengan perangkat hardware tertentu.
  - *English:* A **driver** is software that allows the operating system to communicate with a specific hardware device.

---

[Sebelumnya](06-dari-tombol-power-sampai-program-jalan.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](08-file-dan-folder.md)
