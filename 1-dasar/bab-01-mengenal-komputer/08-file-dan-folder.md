# 1.8 File dan Folder

> **Ibaratnya:** File seperti selembar kertas. Folder seperti map untuk mengelompokkannya.

**File adalah kumpulan byte di disk yang diberi nama.** Foto, lagu, dan program semuanya file.

## Huruf di belakang titik

| Nama&emsp;&emsp; | Isinya |
|:---|:---|
| `foto.jpg` | gambar |
| `lagu.mp3` | suara |
| `Program.cs` | kode C# |
| `game.exe` | program yang bisa dijalankan |

Bagian setelah titik namanya **ekstensi**. Itu hanya petunjuk. Mengganti nama `foto.jpg` menjadi `foto.mp3` tidak mengubah gambar menjadi lagu, karena byte-nya tetap sama.

## Path: alamat sebuah file

```
C:\Belajar\Bab1\catatan.txt
```

Bacanya: di disk `C:`, folder `Belajar`, folder `Bab1`, file `catatan.txt`.

| Jenis&emsp;&emsp; | Contoh&emsp;&emsp; | Artinya |
|:---|:---|:---|
| lengkap (absolute) | `C:\Belajar\Bab1\catatan.txt` | dari awal disk |
| relatif | `Bab1\catatan.txt` | dari folder tempat kamu sekarang |

## Yang perlu diingat

- File = byte yang punya nama.
- Path = letak file di disk.

## Definisi (untuk interview)

- **File** adalah kumpulan data yang diberi nama dan disimpan di storage.
  - *English:* A **file** is a named collection of data kept in storage.
- **Folder** (*directory*) adalah struktur untuk mengelompokkan file dan folder lain secara bertingkat.
  - *English:* A **folder** (directory) is a structure that groups files and other folders in a hierarchy.
- **Path** adalah teks yang menunjukkan lokasi sebuah file atau folder di dalam file system.
  - *English:* A **path** is a string that identifies the location of a file or folder in a file system.

---

[Sebelumnya](07-jenis-jenis-software.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](../bab-02-angka/01-bit-dan-byte.md)
