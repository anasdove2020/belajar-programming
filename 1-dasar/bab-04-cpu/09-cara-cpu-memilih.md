# 4.9 Cara CPU Memilih (`if`)

CPU tidak mengenal kata "jika". Ia hanya bisa **membandingkan** dan **melompat**. Dari dua hal itu, `if` dibuat.

```csharp
if (a == 1)
{
    b = 2;
}
c = 3;
```

Bagi CPU, kira-kira menjadi:

| Area&emsp;&emsp; | Address&emsp;&emsp; | Perintahnya |
|:---|:---|:---|
| 📕 kode | `0x10` | bandingkan `a` dengan 1 |
| 📕 kode | `0x11` | kalau **tidak sama**, lompat ke `0x13` |
| 📕 kode | `0x12` | simpan 2 ke `b` |
| 📕 kode | `0x13` | simpan 3 ke `c` |

## Kalau `a` = 1

Program counter: `0x10`, `0x11`, `0x12`, `0x13`. Semua dikerjakan.

## Kalau `a` = 4

Program counter: `0x10`, `0x11`, **`0x13`**. Perintah di `0x12` dilewati.

## Dari mana `0x11` tahu hasil perbandingannya?

CPU punya catatan kecil bernama **flag**. Isinya hanya ya atau tidak, misalnya "yang barusan dibandingkan itu sama". Perintah lompat membaca catatan ini.

## Mengulang juga dari lompatan

Kalau lompatnya **ke belakang**, perintah yang sama dikerjakan lagi. Itulah perulangan.

| Lompat ke&emsp;&emsp; | Menjadi |
|:---|:---|
| depan | `if` |
| belakang | perulangan |

## Yang perlu diingat

- `if` = bandingkan, lalu lompat.
- Flag mengingat hasil perbandingan.

## Definisi (untuk interview)

- **Conditional branch** adalah instruksi yang mengubah alur program hanya jika suatu kondisi terpenuhi.
  - *English:* A **conditional branch** is an instruction that changes the flow of a program only if a condition is met.
- **Flag** adalah bit status di dalam CPU yang mencatat sifat hasil operasi terakhir, misalnya apakah hasilnya nol.
  - *English:* A **flag** is a status bit in the CPU that records a property of the last operation's result, such as whether it was zero.

---

[Sebelumnya](08-fetch-decode-execute.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](../bab-05-tipe-data/01-variable.md)
