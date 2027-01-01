# 5.11 Bool

> **Ibaratnya:** Seperti saklar: hanya ya atau tidak.

`bool` hanya punya dua nilai: **`true`** (ya) dan **`false`** (tidak).

| Nilai&emsp;&emsp; | Isi memori |
|:---|:---|
| false | `00000000` |
| true | `00000001` |

## Kenapa 1 byte, bukan 1 bit?

Address menunjuk ke satu memory location, dan isinya 8 bit. Satu bit tidak punya address sendiri, jadi ukuran terkecil sebuah variable adalah 1 byte.

## Dipakai untuk apa?

Untuk menyimpan jawaban dari sebuah pertanyaan:

```csharp
int umur = 20;
bool dewasa = umur >= 17;   // true
```

Tanda pembandingnya:

| Tanda&emsp;&emsp; | Artinya |
|:---|:---|
| `>` | lebih besar |
| `<` | lebih kecil |
| `>=` | lebih besar atau sama dengan |
| `<=` | lebih kecil atau sama dengan |
| `==` | sama dengan |
| `!=` | tidak sama dengan |

Perhatikan bedanya:

- `=` artinya **simpan ke**
- `==` artinya **apakah sama?**

Contoh: `70 > 70` hasilnya `false`, sedangkan `70 >= 70` hasilnya `true`.

## Yang perlu diingat

- Isinya hanya `true` atau `false`.
- Ukurannya 1 byte.

## Definisi (untuk interview)

- **Boolean** (`bool`) adalah tipe data yang hanya punya dua nilai, `true` atau `false`, dan dipakai untuk menyatakan hasil sebuah kondisi.
  - *English:* A **Boolean** (`bool`) is a data type with only two values, `true` or `false`, used to represent the result of a condition.

---

[Sebelumnya](10-string.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](../bab-06-memori-program/01-array.md)
