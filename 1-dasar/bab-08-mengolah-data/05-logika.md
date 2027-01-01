# 8.5 Logika: Dan, Atau, Bukan

> **Ibaratnya:** "Boleh main kalau PR selesai **dan** kamar rapi." Dua syarat digabung menjadi satu jawaban.

Untuk menggabungkan beberapa pertanyaan ya atau tidak.

| Operator&emsp;&emsp; | Dibaca&emsp;&emsp; | Hasilnya `true` kalau |
|:---|:---|:---|
| `&&` | dan | **keduanya** `true` |
| `\|\|` | atau | **salah satu** atau keduanya `true` |
| `!` | bukan | dibalik |

## Tabel lengkapnya

| a&emsp;&emsp; | b&emsp;&emsp; | `a && b`&emsp;&emsp; | `a \&emsp;&emsp; |\&emsp;&emsp; | b` |
|:---|:---|:---|:---|
| false | false | false | false |
| false | true | false | true |
| true | false | false | true |
| true | true | true | true |

## Contoh

```csharp
int umur = 20;
bool punyaKartu = false;

Console.WriteLine(umur >= 17 && punyaKartu);    // False
Console.WriteLine(umur >= 17 || punyaKartu);    // True
Console.WriteLine(!punyaKartu);                 // True
```

## Berhenti lebih awal

Pada `a && b`, kalau `a` sudah `false`, `b` tidak diperiksa, karena hasilnya pasti `false`. Ini berguna untuk menghindari error:

```csharp
int[]? x = null;
if (x != null && x.Length > 0)
{
    Console.WriteLine(x[0]);
}
Console.WriteLine("aman");
```

`x.Length` tidak pernah dibaca, jadi tidak ada error.

## Yang perlu diingat

- `&&` butuh semua, `||` cukup satu.
- Taruh pemeriksaan `null` di sebelah kiri.

## Definisi (untuk interview)

- **Operator logika** adalah operator yang menggabungkan atau membalik nilai boolean: AND (`&&`), OR (`||`), dan NOT (`!`).
  - *English:* A **logical operator** combines or inverts Boolean values: AND (`&&`), OR (`||`), and NOT (`!`).
- **Short-circuit evaluation** adalah perilaku tidak memeriksa sisi kanan jika hasilnya sudah pasti dari sisi kiri.
  - *English:* **Short-circuit evaluation** means the right side is not evaluated if the left side already determines the result.

---

[Sebelumnya](04-else-dan-switch.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](06-perulangan.md)
