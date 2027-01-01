# 15.3 Database dan SQL

**Database** adalah program khusus untuk menyimpan data dalam jumlah besar dan mencarinya dengan cepat. **SQL** adalah bahasa untuk memintanya.

Tabel `siswa`:

| id&emsp;&emsp; | nama&emsp;&emsp; | umur |
|:---|:---|:---|
| 1 | Budi | 20 |
| 2 | Ani | 25 |

## Kenapa tidak memakai file saja?

- Bisa mencari tanpa membaca semua data.
- Aman dipakai banyak orang bersamaan.
- Tidak rusak kalau listrik mati di tengah jalan.

## Empat perintah dasar

```sql
INSERT INTO siswa (id, nama, umur) VALUES (3, 'Citra', 22);

SELECT nama FROM siswa WHERE umur > 21 ORDER BY nama;

UPDATE siswa SET umur = 21 WHERE id = 1;

DELETE FROM siswa WHERE id = 2;
```

`UPDATE` atau `DELETE` tanpa `WHERE` mengenai **semua baris**.

## Primary key dan foreign key

- **Primary key:** kolom yang unik untuk setiap baris, seperti `id`.
- **Foreign key:** kolom yang menunjuk ke baris di tabel lain. Mirip object yang menyimpan address object lain.

Tabel `nilai`:

| id&emsp;&emsp; | siswa_id&emsp;&emsp; | angka |
|:---|:---|:---|
| 1 | 1 | 80 |

```sql
SELECT siswa.nama, nilai.angka
FROM siswa
JOIN nilai ON nilai.siswa_id = siswa.id;
```

`JOIN` menggabungkan dua tabel. Hasilnya: Budi, 80.

## Yang perlu diingat

- Satu tabel untuk satu jenis data, lalu hubungkan dengan id.

## Definisi (untuk interview)

- **Relational database** adalah database yang menyimpan data dalam tabel yang saling berhubungan.
  - *English:* A **relational database** stores data in tables that are related to each other.
- **SQL** (*Structured Query Language*) adalah bahasa untuk mendefinisikan, membaca, dan mengubah data di relational database.
  - *English:* **SQL** (Structured Query Language) is a language for defining, reading, and modifying data in a relational database.
- **Primary key** adalah kolom yang mengenali setiap baris secara unik. **Foreign key** adalah kolom yang merujuk ke key di tabel lain.
  - *English:* A **primary key** is a column that uniquely identifies each row. A **foreign key** is a column that refers to a key in another table.

---

[Sebelumnya](02-json.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](04-csharp-dengan-database.md)
