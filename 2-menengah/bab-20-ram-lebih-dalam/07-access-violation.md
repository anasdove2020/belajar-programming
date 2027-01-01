# 20.7 Access Violation

> **Ibaratnya:** Membuka pintu kamar orang lain. Kuncinya tidak cocok, dan petugas langsung datang.

Setiap page punya izin:

| Izin&emsp;&emsp; | Contoh area |
|:---|:---|
| baca dan jalankan | kode |
| baca dan tulis | stack, heap |
| tidak ada | address yang tidak dipakai |

Kalau program membaca address tanpa izin, CPU menolak dan memberi tahu sistem operasi. Program biasanya **dihentikan**. Di Windows namanya **access violation**, di Linux **segmentation fault**.

## Hubungannya dengan null

`null` adalah address 0, dan page di sekitar 0 sengaja **tidak diberi izin**. Jadi membuka `null` pasti ketahuan.

Di C#, .NET menangkapnya dan mengubahnya menjadi `NullReferenceException`, yang lebih mudah dibaca.

## Kenapa jarang terjadi di C#?

Karena C# menjaganya lebih dulu. Index array diperiksa, dan kamu tidak memegang address secara langsung. Di C atau C++, kesalahan seperti ini jauh lebih sering.

## Yang perlu diingat

- Setiap page punya izin.
- Melanggar izin membuat program dihentikan.

## Definisi (untuk interview)

- **Access violation** (*segmentation fault* di Linux) adalah error saat program mengakses memori yang tidak dipetakan untuknya atau tidak sesuai izinnya.
  - *English:* An **access violation** (a segmentation fault on Linux) is an error that occurs when a program accesses memory that is not mapped for it or that it has no permission to use.
- **Memory protection** adalah mekanisme yang mencegah process mengakses memori yang bukan haknya.
  - *English:* **Memory protection** is a mechanism that prevents a process from accessing memory it has no right to use.

---

[Sebelumnya](06-page-fault-dan-pagefile.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](08-fragmentation.md)
