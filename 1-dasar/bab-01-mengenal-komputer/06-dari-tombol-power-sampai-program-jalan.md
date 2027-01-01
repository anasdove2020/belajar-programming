# 1.6 Dari Tombol Power Sampai Program Jalan

Apa yang terjadi saat komputer dinyalakan?

| Urutan&emsp;&emsp; | Yang terjadi |
|:---|:---|
| 1 | Listrik mengalir, CPU mulai bekerja |
| 2 | CPU membaca perintah pertamanya dari chip kecil di motherboard |
| 3 | Perintah itu memeriksa RAM, disk, dan keyboard |
| 4 | Windows disalin dari disk ke RAM |
| 5 | CPU mengerjakan perintah Windows, lalu muncul layar utama |

**Kenapa perlu chip khusus di nomor 2?** Karena saat baru menyala, isi RAM belum berguna. Jadi perintah pertama harus diambil dari tempat yang isinya tidak hilang. Program di chip itu bernama **UEFI** (dulu BIOS).

## Saat kamu membuka sebuah program

| Urutan&emsp;&emsp; | Yang terjadi |
|:---|:---|
| 1 | Kamu klik dua kali |
| 2 | Windows mencari file programnya di disk |
| 3 | Perintahnya disalin ke RAM |
| 4 | CPU mulai mengerjakan perintah yang pertama |

Jadi program punya dua keadaan: **diam** di disk, dan **berjalan** di RAM.

## Yang perlu diingat

- Sebelum dikerjakan CPU, program masuk dulu ke RAM.
- Makanya dua bab setelah angka adalah tentang RAM dan CPU.

## Definisi (untuk interview)

- **Booting** adalah proses menyalakan komputer, dari inisialisasi hardware oleh firmware sampai sistem operasi dimuat ke RAM dan siap dipakai.
  - *English:* **Booting** is the process of starting a computer, from hardware initialization by the firmware until the operating system is loaded into RAM and ready to use.
- **Firmware** adalah software yang tersimpan di memori non-volatile pada hardware dan mengendalikan fungsi dasarnya.
  - *English:* **Firmware** is software stored in non-volatile memory on a hardware device that controls its basic functions.

---

[Sebelumnya](05-bahasa-pemrograman.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](07-jenis-jenis-software.md)
