# 21.6 File System

> **Ibaratnya:** Perpustakaan. Bukunya tersebar di rak, tetapi ada katalog yang mencatat letaknya.

Disk hanya deretan blok bernomor. Ia tidak tahu apa itu "file" atau "folder". Yang mengaturnya adalah **file system**, bagian dari sistem operasi.

| Yang dicatat&emsp;&emsp; | Contoh |
|:---|:---|
| nama file | `catatan.txt` |
| ukuran | 5.000 byte |
| blok yang dipakai | 12 dan 90 |
| waktu diubah | 1 Januari 2027 |
| hak akses | siapa boleh membaca |

Satu blok umumnya 4 KB. Jadi file 5.000 byte memakai 2 blok, dan sisanya tidak terpakai.

## Kenapa memindahkan file bisa sekejap?

Kalau masih di disk yang sama, yang diubah hanya **catatannya**. Isi filenya tidak ikut pindah.

Menghapus juga begitu: bloknya hanya ditandai kosong. Karena itu file yang terhapus kadang masih bisa dikembalikan.

## Kalau listrik mati di tengah menulis?

File system modern mencatat dulu **rencananya** di buku harian bernama **journal**. Saat menyala lagi, pekerjaan yang belum selesai bisa dirapikan.

## Nama-namanya

| File system&emsp;&emsp; | Dipakai di |
|:---|:---|
| NTFS | Windows |
| ext4 | Linux |
| APFS | Mac |
| exFAT | flashdisk |

## Yang perlu diingat

- File system = katalog yang mengubah nama menjadi letak blok.

## Definisi (untuk interview)

- **File system** adalah cara sistem operasi mengatur, menamai, dan menyimpan file di storage, misalnya NTFS dan ext4.
  - *English:* A **file system** is the way an operating system organizes, names, and stores files on a storage device, such as NTFS and ext4.
- **Metadata** adalah data tentang file, seperti nama, ukuran, waktu, dan izin akses.
  - *English:* **Metadata** is data about a file, such as its name, size, timestamps, and permissions.

---

[Sebelumnya](05-scheduler-dan-context-switch.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](../../3-mahir/bab-22-banyak-pekerjaan/01-process-dan-thread.md)
