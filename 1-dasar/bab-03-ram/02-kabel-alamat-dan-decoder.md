# 3.2 Kabel Alamat dan Decoder

RAM punya miliaran memory location. Bagaimana caranya menemukan **satu** saja, dengan sangat cepat?

## Kabel alamat

CPU mengirim address ke RAM lewat **kabel**. Setiap kabel membawa 1 bit: ada listrik (1) atau tidak (0).

Dengan 2 kabel, ada 4 pola. Jadi bisa memilih 4 memory location:

| Kabel&emsp;&emsp; | Memory location yang dipilih |
|:---|:---|
| 00 | nomor 0 |
| 01 | nomor 1 |
| 10 | nomor 2 |
| 11 | nomor 3 |

Tambah satu kabel, jumlahnya menjadi dua kali lipat:

| Jumlah kabel&emsp;&emsp; | Memory location yang bisa dipilih |
|:---|:---|
| 1 | 2 |
| 2 | 4 |
| 3 | 8 |
| 4 | 16 |
| 10 | 1.024 |

## Decoder: penjaga pintu

Bayangkan setiap memory location punya penjaga, dan setiap penjaga hanya hafal **satu pola**.

CPU mengirim `10`. Semua penjaga mendengarnya **bersamaan**:

| Penjaga&emsp;&emsp; | Pola yang dihafal&emsp;&emsp; | Membuka pintu? |
|:---|:---|:---|
| 0 | 00 | tidak |
| 1 | 01 | tidak |
| 2 | 10 | **ya** |
| 3 | 11 | tidak |

Kumpulan penjaga ini namanya **decoder**. Karena semuanya memeriksa bersamaan, tidak perlu mencari satu per satu. Itulah kenapa cepat.

## Address tidak disimpan di dalamnya

Di dalam memory location hanya ada value. Nomornya tidak ditulis di sana. Address adalah **posisi**, seperti "kursi ketiga dari kiri" yang tetap kursi ketiga walaupun tidak ditempeli nomor.

## Disusun seperti bioskop

Kalau 64 kursi dijejer lurus, perlu 64 kabel pemilih. Kalau disusun 8 baris dan 8 kolom, cukup 8 + 8 = **16** kabel.

Jadi address dipotong dua: sebagian untuk memilih **baris**, sebagian untuk memilih **kolom**.

```
010011  -->  010 (baris 2)  dan  011 (kolom 3)
```

## Yang perlu diingat

- Address dikirim lewat kabel, satu kabel satu bit.
- Decoder membuka tepat satu memory location.

## Definisi (untuk interview)

- **Address bus** adalah jalur yang membawa address dari CPU ke memori. Lebarnya menentukan berapa banyak lokasi yang bisa dituju.
  - *English:* The **address bus** is the set of lines that carries an address from the CPU to memory. Its width determines how many locations can be addressed.
- **Address decoder** adalah rangkaian yang mengubah address biner menjadi sinyal untuk memilih satu lokasi memori.
  - *English:* An **address decoder** is a circuit that converts a binary address into a signal that selects one memory location.

---

[Sebelumnya](01-ram-dan-memory-location.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](../bab-04-cpu/01-apa-itu-cpu.md)
