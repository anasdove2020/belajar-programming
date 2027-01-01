# 18. Bool

`bool` hanya punya dua nilai: **`true`** (ya) dan **`false`** (tidak).

```
Nilai | Isi memori
------|-----------
false | 00000000
true  | 00000001
```

## Kenapa 1 byte, bukan 1 bit?

Address menunjuk ke satu memory location, dan isinya 8 bit. Satu bit tidak punya address sendiri, jadi ukuran terkecil sebuah variable adalah 1 byte.

## Dipakai untuk apa?

Untuk menyimpan jawaban dari sebuah pertanyaan:

```csharp
int umur = 20;
bool dewasa = umur >= 17;   // true
```

Tanda pembandingnya:

```
Tanda | Artinya
------|-----------------------------
>     | lebih besar
<     | lebih kecil
>=    | lebih besar atau sama dengan
<=    | lebih kecil atau sama dengan
==    | sama dengan
!=    | tidak sama dengan
```

Perhatikan bedanya:

- `=` artinya **simpan ke**
- `==` artinya **apakah sama?**

Contoh: `70 > 70` hasilnya `false`, sedangkan `70 >= 70` hasilnya `true`.

## Yang perlu diingat

- Isinya hanya `true` atau `false`.
- Ukurannya 1 byte.

---

[Sebelumnya](17-string.md) | [Daftar isi](daftar-isi.md) | [Berikutnya](19-if.md)
