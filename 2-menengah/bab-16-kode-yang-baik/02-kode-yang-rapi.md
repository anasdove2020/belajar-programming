# 16.2 Kode yang Rapi

Kode lebih sering **dibaca** daripada ditulis.

```csharp
// sulit dibaca
int f(int[] a)
{
    int t = 0;
    for (int i = 0; i < a.Length; i++) if (a[i] > 70) t++;
    return t;
}

// mudah dibaca
const int BatasLulus = 70;

int HitungYangLulus(int[] nilai)
{
    int jumlah = 0;
    foreach (int n in nilai)
    {
        if (n > BatasLulus)
        {
            jumlah++;
        }
    }
    return jumlah;
}
```

Bagi komputer, keduanya sama. Bagi manusia, sangat berbeda.

## Kebiasaan di C#

| Untuk&emsp;&emsp; | Gaya&emsp;&emsp; | Contoh |
|:---|:---|:---|
| Class, method, property | PascalCase | `HitungTotal` |
| Variable, parameter | camelCase | `totalHarga` |
| Field private | garis bawah di depan | `_saldo` |
| Interface | diawali I | `IPengirim` |

## Aturan sederhana

1. Nama menjelaskan **isi atau tujuannya**.
2. Satu method mengerjakan satu hal.
3. Jangan menyalin kode yang sama. Jadikan method.
4. Beri nama pada angka penting, seperti `BatasLulus`.
5. Komentar menjelaskan **kenapa**, bukan apa.

Mengubah susunan kode tanpa mengubah hasilnya disebut **refactoring**.

## Yang perlu diingat

- Kalau butuh komentar panjang untuk menjelaskan, mungkin namanya kurang jelas.

## Definisi (untuk interview)

- **Clean code** adalah kode yang mudah dibaca, dipahami, dan diubah oleh orang lain.
  - *English:* **Clean code** is code that is easy for others to read, understand, and change.
- **Refactoring** adalah memperbaiki susunan kode tanpa mengubah perilakunya.
  - *English:* **Refactoring** is improving the structure of code without changing its behavior.
- **DRY** (*Don't Repeat Yourself*) adalah prinsip menghindari pengulangan pengetahuan atau logika yang sama.
  - *English:* **DRY** (Don't Repeat Yourself) is a principle of avoiding duplicated knowledge or logic.

---

[Sebelumnya](01-git.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](03-unit-test.md)
