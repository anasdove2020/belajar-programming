# 7. Cara CPU Bekerja

**RAM menyimpan, CPU mengolah.**

## Bagian CPU yang perlu dikenal

```
Istilah         | Perumpamaan        | Tugasnya
----------------|--------------------|-----------------------------------
Register        | tangan CPU         | memegang data yang sedang diolah
Program counter | penunjuk perintah  | mencatat address perintah berikutnya
```

## Perintah juga berupa angka

Perintah (instruction) disimpan di RAM, sama seperti data. Setiap jenis perintah punya nomor yang disebut **opcode**.

Ini contoh **buatan** supaya mudah dipahami. CPU asli punya nomor yang berbeda:

```
Opcode | Artinya                    | Angka yang mengikuti
-------|----------------------------|---------------------
1      | tulis nilai ke address     | address, nilai
2      | baca address ke register   | address
3      | tambah nilai ke register   | nilai
4      | simpan register ke address | address
```

## Contoh: y = x + 2

Misalnya `x` ada di address 70 (isinya 7) dan `y` di address 71.

```
Perintah | Artinya                      | Isi register
---------|------------------------------|-------------
2 70     | baca address 70              | 7
3 2      | tambah 2                     | 9
4 71     | simpan ke address 71         | 9
```

Sekarang `y` berisi 9, dan `x` tetap 7. Membaca tidak menghapus isinya.

## Dari mana CPU tahu itu perintah atau data?

Dari isinya saja tidak bisa dibedakan, karena semuanya bit. CPU tahu dari **program counter**: angka di address yang ditunjuknya dibaca sebagai perintah.

Supaya tidak tercampur, perintah dan data diletakkan di area berbeda. Sistem operasi juga menandai area data sebagai tidak boleh dijalankan.

## Yang perlu diingat

- CPU mengambil data dari RAM ke register, mengolahnya, lalu menyimpannya kembali.
- Perintah dan data sama-sama berupa bit di RAM.
- Program counter menunjuk perintah berikutnya.

---

[Sebelumnya](06-kabel-alamat-dan-decoder.md) | [Daftar isi](daftar-isi.md) | [Berikutnya](08-variable.md)
