# 5.9 Char

> **Ibaratnya:** Seperti nomor punggung pemain. Yang dicatat nomornya, dan dari nomor itu kita tahu siapa orangnya.

`char` menyimpan **satu karakter**.

```csharp
char huruf = 'A';
```

## Setiap karakter punya nomor

Memori hanya bisa menyimpan bit, jadi setiap karakter diberi nomor:

| Karakter&emsp;&emsp; | Nomor |
|:---|:---|
| spasi | 32 |
| 0 - 9 | 48 - 57 |
| A - Z | 65 - 90 |
| a - z | 97 - 122 |

Nomornya berurutan, jadi cukup ingat **48, 65, dan 97**. Contohnya, k adalah huruf ke-11, jadi nomornya 97 + 10 = 107.

```
'k'  ->  107  ->  00000000 01101011
```

## Jangan tertukar

| Ditulis&emsp;&emsp; | Artinya&emsp;&emsp; | Nomor |
|:---|:---|:---|
| `'\0'` | tidak ada karakter | 0 |
| `' '` | spasi | 32 |
| `'0'` | karakter nol | 48 |

Karakter `'5'` (nomor 53) juga berbeda dari angka `5`.

## Kenapa '0' mulai dari 48?

Nomor 0 sampai 31 dipakai untuk karakter perintah, seperti tab (9) dan pindah baris (10).

Nomor 48 dipilih supaya 4 bit terakhirnya sama dengan angkanya: `'9'` = `0011 1001`, dan `1001` = 9.

## Kenapa 2 byte?

1 byte hanya punya 256 pola, tidak cukup untuk huruf Arab, Jepang, Mandarin, dan lainnya. 2 byte punya 65.536 pola. Daftar nomor karakter dunia ini bernama **Unicode**.

Di bahasa C dan C++, `char` hanya 1 byte.

## Yang perlu diingat

- `char` = satu karakter, 2 byte, kutip satu.
- Yang disimpan adalah nomor karakternya.
- Huruf besar dan kecil nomornya berbeda, selisihnya 32.

## Definisi (untuk interview)

- **char** adalah tipe data C# berukuran 16 bit yang menyimpan satu unit kode UTF-16.
  - *English:* **char** is a 16-bit C# data type that stores a single UTF-16 code unit.
- **Unicode** adalah standar yang memberi nomor unik (*code point*) untuk setiap karakter. Sebagian karakter, misalnya emoji, butuh dua `char`.
  - *English:* **Unicode** is a standard that assigns a unique number (code point) to every character. Some characters, such as emoji, need two `char` values.

---

[Sebelumnya](08-memilih-tipe-berkoma.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](10-string.md)
