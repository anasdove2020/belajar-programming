# 21.1 Kernel dan System Call

> **Ibaratnya:** Di bank, kamu tidak boleh masuk ke brankas. Kamu mengisi formulir di loket, lalu petugas yang mengambilkan.

**Kernel** adalah inti sistem operasi. Ia boleh melakukan semuanya: mengatur memori, disk, dan semua alat.

CPU punya dua mode kerja:

| Mode&emsp;&emsp; | Siapa&emsp;&emsp; | Boleh apa |
|:---|:---|:---|
| **User mode** | aplikasi | hanya memorinya sendiri |
| **Kernel mode** | sistem operasi | semuanya |

Yang menjaga batas ini adalah **CPU**, bukan sekadar janji. Perintah terlarang di user mode langsung ditolak.

## Kalau aplikasi butuh sesuatu?

Ia meminta lewat loket, namanya **system call**:

| Urutan&emsp;&emsp; | Yang terjadi saat membaca file |
|:---|:---|
| 1 | Aplikasi: "tolong bacakan file ini" |
| 2 | CPU pindah ke kernel mode |
| 3 | Kernel memeriksa: boleh tidak? |
| 4 | Kernel membaca disk |
| 5 | CPU kembali ke user mode dengan hasilnya |

`File.ReadAllText` dan `Console.WriteLine` akhirnya melewati jalan ini.

## Kenapa dipisah?

Supaya satu aplikasi yang rusak tidak ikut merusak seluruh komputer. Kalau kernel atau driver yang rusak, Windows menampilkan **layar biru**.

Bolak-balik ini juga butuh waktu. Jadi membaca file sekaligus lebih cepat daripada meminta satu byte berkali-kali.

## Yang perlu diingat

- Aplikasi di user mode, kernel di kernel mode.
- System call = cara meminta bantuan kernel.

## Definisi (untuk interview)

- **Kernel** adalah inti sistem operasi yang mengelola CPU, memori, dan perangkat dengan hak akses penuh.
  - *English:* The **kernel** is the core of an operating system, managing the CPU, memory, and devices with full privileges.
- **System call** adalah mekanisme bagi program untuk meminta layanan kernel.
  - *English:* A **system call** is the mechanism a program uses to request a service from the kernel.
- **User mode** dan **kernel mode** adalah dua tingkat hak akses CPU yang memisahkan aplikasi dari kernel.
  - *English:* **User mode** and **kernel mode** are two CPU privilege levels that separate applications from the kernel.

---

[Sebelumnya](../bab-20-ram-lebih-dalam/10-memory-leak.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](02-interrupt.md)
