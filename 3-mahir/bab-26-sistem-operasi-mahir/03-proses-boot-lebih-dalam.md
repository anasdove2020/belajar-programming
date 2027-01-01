# 26.3 Proses Boot Lebih Dalam

> **Ibaratnya:** Lomba estafet. Setiap pelari hanya tahu satu hal: kepada siapa tongkatnya diserahkan.

| Urutan&emsp;&emsp; | Siapa&emsp;&emsp; | Tugasnya |
|:---|:---|:---|
| 1 | CPU | mulai dari address yang sudah ditentukan pabrik |
| 2 | **UEFI** | memeriksa hardware, menyiapkan RAM |
| 3 | **Boot manager** | mencari sistem operasi di disk |
| 4 | **OS loader** | memuat kernel dan driver penting ke RAM |
| 5 | **Kernel** | menyiapkan page table, interrupt, dan scheduler |
| 6 | Process pertama | menyalakan layanan dan layar login |

## Kenapa bertahap?

Karena setiap tahap hanya punya sedikit kemampuan. Di awal, RAM saja belum siap dipakai. UEFI kecil dan sederhana, tugasnya cukup sampai bisa memuat program yang lebih besar.

Kata *boot* berasal dari ungkapan Inggris tentang mengangkat diri sendiri dengan menarik tali sepatu bot.

## Secure Boot

Bagaimana kalau loader-nya diganti orang jahat? Ia akan berkuasa sebelum antivirus menyala.

Dengan **Secure Boot**, setiap tahap memeriksa **tanda tangan digital** tahap berikutnya. Kalau tidak cocok, prosesnya dihentikan. Rangkaian ini namanya **chain of trust**.

## Yang perlu diingat

- Setiap tahap memuat tahap berikutnya.
- Kepercayaan juga disambung dari tahap ke tahap.

## Definisi (untuk interview)

- **UEFI** (*Unified Extensible Firmware Interface*) adalah standar antarmuka antara firmware dan sistem operasi, pengganti BIOS.
  - *English:* **UEFI** (Unified Extensible Firmware Interface) is a standard interface between the firmware and the operating system, and the successor to BIOS.
- **Bootloader** adalah program kecil yang memuat kernel ke memori.
  - *English:* A **bootloader** is a small program that loads the kernel into memory.
- **Secure Boot** adalah fitur UEFI yang hanya menjalankan software boot dengan tanda tangan digital tepercaya.
  - *English:* **Secure Boot** is a UEFI feature that only runs boot software with a trusted digital signature.

---

[Sebelumnya](02-komunikasi-antar-process.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](04-virtual-machine-dan-container.md)
