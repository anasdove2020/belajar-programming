# 5. RAM dan Memory Location

## RAM

RAM adalah tempat komputer menyimpan data yang **sedang dipakai**.

```
     | Kecepatan     | Saat listrik mati
-----|---------------|------------------
RAM  | sangat cepat  | isinya hilang
SSD  | lebih lambat  | isinya tetap ada
```

## Memory location = rumah

Bayangkan RAM sebagai deretan rumah:

```
Perumpamaan  | Istilah asli
-------------|----------------------------
Rumah        | memory location (1 byte)
Nomor rumah  | address
Isi rumah    | value
```

Contohnya:

```
Address | Isi
--------|---------
100     | 00000101
101     | 01000001
102     | 00000000
```

Setiap memory location berisi 8 bit, dan nomornya dimulai dari **0**.

**Jangan tertukar:** address adalah *di mana* letaknya, value adalah *apa* isinya.

## Apakah ada rumah kosong?

Tidak ada. Setiap bit pasti 0 atau 1, jadi setiap rumah selalu punya isi.

Saat komputer baru menyala, isinya tidak bisa ditebak. Isi yang tidak kita tentukan ini disebut **nilai sampah** (garbage). Karena itu, variable perlu diberi nilai awal sebelum dibaca.

## Ukuran RAM

RAM 8 GB berarti punya sekitar 8 miliar memory location, karena 1 location = 1 byte.

## Yang perlu diingat

- 1 memory location = 1 byte = 8 bit.
- Address = posisi, value = isi.
- Isi RAM hilang saat listrik mati.

---

[Sebelumnya](04-heksadesimal.md) | [Daftar isi](daftar-isi.md) | [Berikutnya](06-kabel-alamat-dan-decoder.md)
