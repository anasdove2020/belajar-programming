# 16.4 SOLID

Lima panduan supaya kode mudah diubah.

| Huruf&emsp;&emsp; | Nama&emsp;&emsp; | Artinya |
|:---|:---|:---|
| S | Single Responsibility | satu class, satu alasan untuk berubah |
| O | Open/Closed | tambah kemampuan tanpa membongkar kode lama |
| L | Liskov Substitution | turunan harus bisa menggantikan induknya |
| I | Interface Segregation | interface kecil lebih baik daripada satu yang besar |
| D | Dependency Inversion | bergantung pada interface, bukan class tertentu |

## S: satu tanggung jawab

Class `Laporan` yang menghitung, mencetak, dan mengirim email akan berubah karena tiga alasan berbeda. Pecah menjadi tiga class.

## O: terbuka untuk ditambah

Daripada menambah `if` setiap ada bentuk baru, buat class baru yang memakai interface yang sama.

## L: turunan bisa menggantikan

`Burung` punya `Terbang()`, lalu `Penguin` mewarisinya dan melempar error. Kode yang menerima `Burung` jadi rusak. Berarti pewarisannya salah.

## I: interface kecil

`IPrinter` berisi `Cetak()`, `Scan()`, dan `Fax()`. Printer sederhana terpaksa menulis `Fax()` yang tidak bisa dipakai. Pisahkan.

## D: bergantung pada interface

Dijelaskan di catatan berikutnya, [Dependency injection](05-dependency-injection.md).

## Yang perlu diingat

- Ini panduan, bukan hukum. Program kecil tidak perlu dipecah menjadi puluhan class.

## Definisi (untuk interview)

- **SOLID** adalah lima prinsip desain berorientasi object:
  - *English:* **SOLID** is a set of five object-oriented design principles:
- **S**, *Single Responsibility*: satu class hanya punya satu alasan untuk berubah.
  - *English:* **S**, Single Responsibility: a class should have only one reason to change.
- **O**, *Open/Closed*: terbuka untuk ditambah, tertutup untuk diubah.
  - *English:* **O**, Open/Closed: open for extension, closed for modification.
- **L**, *Liskov Substitution*: class turunan harus bisa menggantikan base class-nya tanpa merusak program.
  - *English:* **L**, Liskov Substitution: a derived class must be able to replace its base class without breaking the program.
- **I**, *Interface Segregation*: jangan memaksa pemakai bergantung pada method yang tidak dipakainya.
  - *English:* **I**, Interface Segregation: clients should not be forced to depend on methods they do not use.
- **D**, *Dependency Inversion*: bergantunglah pada abstraksi, bukan pada implementasi konkret.
  - *English:* **D**, Dependency Inversion: depend on abstractions, not on concrete implementations.

---

[Sebelumnya](03-unit-test.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](05-dependency-injection.md)
