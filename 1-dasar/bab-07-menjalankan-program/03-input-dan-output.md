# 7.3 Input dan Output

> **Ibaratnya:** Seperti percakapan: program bertanya, kamu menjawab.

## Menampilkan ke layar

```csharp
int umur = 4;
Console.WriteLine("Umur: " + umur);
Console.WriteLine($"Umur: {umur}");
```

Keduanya menampilkan `Umur: 4`. Cara kedua memakai `$` di depan tanda kutip, dan variable ditulis di dalam `{ }`. Cara ini lebih mudah dibaca.

| Perintah&emsp;&emsp; | Hasilnya |
|:---|:---|
| `Console.WriteLine` | tampilkan, lalu pindah baris |
| `Console.Write` | tampilkan, tetap di baris yang sama |

## Menerima ketikan

```csharp
Console.Write("Nama: ");
string? nama = Console.ReadLine();
Console.WriteLine($"Halo, {nama}");
```

Program berhenti menunggu sampai pengguna menekan Enter.

## Ketikan selalu berupa string

Kalau pengguna mengetik 25, yang diterima adalah **tulisan** "25", bukan angka. Harus diubah dulu:

```csharp
string ketikan = "25";
int umur = int.Parse(ketikan);
Console.WriteLine(umur + 1);      // 26
Console.WriteLine(ketikan + 1);   // 251, karena tulisan disambung
```

## Yang perlu diingat

- `WriteLine` untuk menampilkan, `ReadLine` untuk menerima.
- Hasil `ReadLine` selalu `string`.

## Definisi (untuk interview)

- **Input** adalah data yang masuk ke program, dan **output** adalah data yang dikeluarkannya.
  - *English:* **Input** is data that goes into a program, and **output** is data that comes out of it.
- **Standard input/output** (stdin/stdout) adalah jalur teks bawaan sebuah program, biasanya terhubung ke keyboard dan layar terminal.
  - *English:* **Standard input/output** (stdin/stdout) are a program's default text streams, usually connected to the keyboard and the terminal screen.

---

[Sebelumnya](02-build-dan-run.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](04-membaca-pesan-error.md)
