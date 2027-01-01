# 8. Variable

## Variable = nama untuk lokasi memori

Mengingat "address 700" itu sulit. Jadi kita memberinya nama:

```csharp
int umur = 20;
```

Artinya: siapkan tempat bernama `umur`, lalu simpan 20 di sana.

## Tanda = artinya "simpan ke"

Bukan "sama dengan" seperti di matematika. Karena itu, kode ini masuk akal:

```csharp
umur = umur + 1;   // ambil isi umur, tambah 1, simpan lagi ke umur
```

## Ke mana perginya nama variable?

**Compiler** adalah program yang menerjemahkan kode menjadi perintah CPU. Compiler-lah yang mengubah nama menjadi lokasi memori:

```
Yang kita tulis | Yang dipakai CPU
----------------|-----------------
umur            | lokasi memorinya
```

Nama `umur` tidak dikirim ke RAM. RAM hanya menerima address dan nilai.

## Siapa yang menentukan lokasinya?

```
Siapa          | Tugasnya
---------------|-----------------------------------------------
Sistem operasi | memberi area memori untuk setiap program
Compiler       | mengatur posisi variable di dalam area itu
RAM            | hanya menyimpan, tidak memilih lokasi
```

## Menyalin nilai

```csharp
int a = 5;
int b = a;
a = 9;
```

Hasilnya `a` = 9 dan `b` tetap **5**. Yang disalin adalah nilainya, jadi keduanya punya tempat sendiri-sendiri.

## Yang perlu diingat

- Variable adalah nama untuk lokasi memori.
- `=` berarti "simpan ke".
- `int b = a;` menyalin nilai, bukan menghubungkan keduanya.

---

[Sebelumnya](07-cara-cpu-bekerja.md) | [Daftar isi](daftar-isi.md) | [Berikutnya](09-tipe-data.md)
