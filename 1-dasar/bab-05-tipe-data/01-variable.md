# 5.1 Variable

Mengingat "angka 2 ada di address `0x100`" itu sulit. Jadi kita memberinya **nama**.

```csharp
int a = 2;
```

Artinya: siapkan tempat di RAM, beri nama `a`, lalu simpan 2 di sana.

Seperti menempelkan **label** di kotak, supaya tidak perlu menghafal nomornya.

## Tanda `=` artinya "simpan ke"

Bukan "sama dengan" seperti di matematika. Bacanya dari **kanan ke kiri**:

```csharp
a = a + 1;
```

| Urutan&emsp;&emsp; | Yang terjadi |
|:---|:---|
| 1 | ambil isi `a`, dapat 2 |
| 2 | tambah 1, menjadi 3 |
| 3 | simpan 3 ke `a` |

## Nama itu untuk siapa?

Untuk **manusia**. CPU dan RAM tidak tahu nama `a`. Compiler yang mengubahnya menjadi tempat sungguhan, misalnya `0x100`.

## Siapa yang menentukan tempatnya?

| Siapa&emsp;&emsp; | Tugasnya |
|:---|:---|
| Sistem operasi | memberi area memori untuk setiap program |
| Compiler | mengatur letak variable di dalam area itu |
| RAM | hanya menyimpan |

## Menyalin

```csharp
int a = 2;
int b = a;
a = 4;
```

Hasilnya `a` = 4 dan `b` tetap **2**. Seperti memfotokopi kertas: kalau kertas aslinya dicoret, fotokopinya tidak ikut tercoret.

## Yang perlu diingat

- Variable = nama untuk tempat di memori.
- `=` artinya simpan ke.
- `int b = a;` menyalin isinya.

## Definisi (untuk interview)

- **Variable** adalah nama yang mewakili tempat penyimpanan sebuah value, dengan tipe data tertentu. Nilainya bisa berubah selama program berjalan.
  - *English:* A **variable** is a name that represents a storage location for a value of a particular data type. Its value can change while the program runs.
- **Assignment** adalah operasi memberikan value ke variable, di C# memakai tanda `=`.
  - *English:* **Assignment** is the operation of giving a value to a variable. In C#, it uses the `=` sign.

---

[Sebelumnya](../bab-04-cpu/09-cara-cpu-memilih.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](02-tipe-data.md)
