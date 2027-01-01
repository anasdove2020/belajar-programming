# 16.1 Git

**Git** menyimpan riwayat perubahan kode, sehingga kamu bisa melihat atau kembali ke versi sebelumnya.

## Alurnya

```
folder kerja  -- git add -->  staging  -- git commit -->  riwayat
```

- **Staging:** perubahan yang dipilih untuk disimpan.
- **Commit:** satu titik simpan, lengkap dengan pesannya.

| Perintah&emsp;&emsp; | Gunanya |
|:---|:---|
| `git init` | mulai memakai Git di folder ini |
| `git status` | melihat apa yang berubah |
| `git diff` | melihat isi perubahannya |
| `git add Program.cs` | memilih file |
| `git commit -m "Tambah menu"` | menyimpan |
| `git log --oneline` | melihat riwayat |

## Branch

Tempat mencoba tanpa mengganggu kode utama.

```
git switch -c fitur-baru
git switch main
git merge fitur-baru
```

(Nama branch utama bisa `main` atau `master`.)

## GitHub

**Git** adalah programnya, di komputermu. **GitHub** adalah tempat menyimpan salinannya di internet. `git push` mengirim, `git pull` mengambil.

## Yang perlu diingat

- Commit kecil dan sering, dengan pesan yang jelas.
- Jangan pernah menyimpan password di Git. Walaupun dihapus, password itu tetap ada di riwayat.

## Definisi (untuk interview)

- **Git** adalah *distributed version control system*, yaitu alat yang mencatat riwayat perubahan file dan setiap salinannya menyimpan riwayat lengkap.
  - *English:* **Git** is a distributed version control system that tracks the history of file changes, where every clone normally holds the full history.
- **Commit** adalah snapshot perubahan yang tersimpan di riwayat. **Branch** adalah jalur pengembangan yang terpisah.
  - *English:* A **commit** is a snapshot of changes saved in the history. A **branch** is a separate line of development.

---

[Sebelumnya](../bab-15-data-dan-web/06-web-api-sederhana.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](02-kode-yang-rapi.md)
