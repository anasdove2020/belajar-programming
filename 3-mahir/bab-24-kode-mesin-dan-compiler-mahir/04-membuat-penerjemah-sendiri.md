# 24.4 Membuat Penerjemah Sendiri

> **Ibaratnya:** Cara terbaik memahami jam adalah membongkar lalu merakitnya sendiri.

Kita buat penerjemah kecil untuk tulisan seperti `2 + 3 * 4`. Tahapnya sama dengan compiler sungguhan.

| Tahap&emsp;&emsp; | Hasilnya untuk `2 + 3 * 4` |
|:---|:---|
| 1. Potong (lexer) | `2`, `+`, `3`, `*`, `4` |
| 2. Susun (parser) | `2 + (3 * 4)` |
| 3. Kerjakan | 14 |

```csharp
Console.WriteLine(new Penerjemah("2 + 3 * 4").Hitung());       // 14
Console.WriteLine(new Penerjemah("(2 + 3) * 4").Hitung());     // 20

class Penerjemah(string teks)
{
    private readonly string _t = teks.Replace(" ", "");
    private int _i = 0;

    public int Hitung()
    {
        return Tambah();
    }

    // tambah: kali, lalu + kali, lalu + kali ...
    private int Tambah()
    {
        int hasil = Kali();
        while (_i < _t.Length && _t[_i] == '+')
        {
            _i++;
            hasil += Kali();
        }
        return hasil;
    }

    // kali: angka, lalu * angka, lalu * angka ...
    private int Kali()
    {
        int hasil = Angka();
        while (_i < _t.Length && _t[_i] == '*')
        {
            _i++;
            hasil *= Angka();
        }
        return hasil;
    }

    private int Angka()
    {
        if (_t[_i] == '(')
        {
            _i++;                       // lewati (
            int dalam = Tambah();
            _i++;                       // lewati )
            return dalam;
        }

        int hasil = 0;
        while (_i < _t.Length && char.IsDigit(_t[_i]))
        {
            hasil = hasil * 10 + (_t[_i] - '0');
            _i++;
        }
        return hasil;
    }
}
```

## Kenapa perkalian dikerjakan dulu?

Karena `Tambah` memanggil `Kali`. Jadi `3 * 4` sudah selesai sebelum dijumlahkan dengan 2. Urutan hitung ternyata berasal dari **siapa memanggil siapa**.

Cara ini namanya **recursive descent parser**.

Penerjemah ini langsung menghitung, jadi ia **interpreter**. Kalau langkah 3 diganti menjadi "tulis perintah CPU-nya", ia menjadi **compiler**.

Contoh ini sengaja tidak memeriksa tulisan yang salah.

## Yang perlu diingat

- Potong, susun, kerjakan.
- Tanda kurung memakai recursion.

## Definisi (untuk interview)

- **Token** adalah satuan terkecil yang bermakna dalam source code, misalnya angka atau tanda `+`.
  - *English:* A **token** is the smallest meaningful unit in source code, such as a number or a `+` sign.
- **Recursive descent parser** adalah parser yang memakai sekumpulan method, biasanya satu untuk setiap aturan tata bahasa, yang saling memanggil.
  - *English:* A **recursive descent parser** is a parser built from a set of methods that call each other, usually one for each grammar rule.

---

[Sebelumnya](03-optimasi-compiler.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](../bab-25-ram-mahir/01-bank-dan-row-buffer.md)
