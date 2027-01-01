# 6. Kabel Alamat dan Decoder

Bagaimana RAM menemukan satu rumah di antara miliaran rumah?

## Address tidak disimpan di rumahnya

Tidak ada label nomor di dalam rumah. Address adalah **posisi**, seperti kursi ketiga dari kiri yang tetap "kursi ketiga" walaupun tidak ditempeli nomor.

## Kabel alamat

CPU mengirim address ke RAM lewat **kabel alamat** (address line). Setiap kabel membawa 1 bit.

```
Kabel alamat | Jumlah rumah | Nomor rumah
-------------|--------------|------------
1            | 2            | 0 - 1
2            | 4            | 0 - 3
4            | 16           | 0 - 15
6            | 64           | 0 - 63
10           | 1.024        | 0 - 1.023
```

Rumusnya: **n kabel = 2 pangkat n rumah**. Tambah satu kabel, jumlah rumahnya menjadi dua kali lipat.

## Decoder

Setiap rumah punya "penjaga" yang mengenali satu pola. Kumpulan penjaga ini disebut **decoder**.

Contoh dengan 2 kabel, saat CPU mengirim `10`:

```
Penjaga rumah | Pola yang dikenali | Buka?
--------------|--------------------|------
0             | 00                 | tidak
1             | 01                 | tidak
2             | 10                 | ya
3             | 11                 | tidak
```

Selalu tepat satu yang terbuka.

## Baris dan kolom

Kalau 64 rumah dijejer lurus, perlu 64 kabel pemilih. Kalau disusun 8 baris x 8 kolom, cukup 8 + 8 = **16** kabel pemilih.

Address-nya dibagi dua. Contohnya rumah 19:

```
19 = 010011
     010      011
     baris 2  kolom 3        (2 x 8 + 3 = 19)
```

## Contoh nyata

Intel 3101, chip memori lama, punya 16 lokasi yang masing-masing berisi 4 bit. Jadi ia butuh 4 kabel alamat.

## Yang perlu diingat

- Address adalah posisi, bukan data yang disimpan.
- n kabel alamat = 2 pangkat n lokasi.
- Decoder mengubah address menjadi satu lokasi yang terpilih.

---

[Sebelumnya](05-ram-dan-memory-location.md) | [Daftar isi](daftar-isi.md) | [Berikutnya](07-cara-cpu-bekerja.md)
