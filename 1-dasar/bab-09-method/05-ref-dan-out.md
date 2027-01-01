# 9.5 Ref dan Out

> **Ibaratnya:** Biasanya kamu memberi fotokopi. Dengan `ref`, kamu memberi kertas aslinya untuk dicoret.

Biasanya method menerima **salinan**. Dengan `ref`, method menerima **address dari variable-nya**, sehingga bisa mengubah variable milik pemanggil.

```csharp
int a = 1;
Ubah(ref a);
Console.WriteLine(a);        // 4

void Ubah(ref int n)
{
    n = 4;
}
```

|&emsp;&emsp; | Yang dikirim&emsp;&emsp; | `a` berubah? |
|:---|:---|:---|
| `Ubah(a)` | salinan value, yaitu 1 | tidak |
| `Ubah(ref a)` | address dari `a` di stack | ya |

## out: untuk mengembalikan lebih dari satu hasil

```csharp
Bagi(7, 2, out int hasil, out int sisa);
Console.WriteLine($"{hasil} sisa {sisa}");     // 3 sisa 1

void Bagi(int a, int b, out int hasil, out int sisa)
{
    hasil = a / b;
    sisa = a % b;
}
```

|&emsp;&emsp; | `ref`&emsp;&emsp; | `out` |
|:---|:---|:---|
| Harus diisi sebelum dikirim | ya | tidak |
| Harus diisi oleh method | tidak | ya |

`int.TryParse` memakai `out`.

## Yang perlu diingat

- `ref` = bekerja langsung pada variable pemanggil.
- Jangan sering dipakai. `return` biasanya lebih mudah dibaca.

## Definisi (untuk interview)

- **ref** adalah kata kunci C# untuk mengirim variable by reference. Variable-nya harus sudah diisi sebelum dikirim.
  - *English:* **ref** is a C# keyword for passing a variable by reference. The variable must be initialized before it is passed.
- **out** juga mengirim by reference, tetapi variable-nya tidak perlu diisi dulu, dan method wajib mengisinya sebelum selesai.
  - *English:* **out** also passes by reference, but the variable does not need to be initialized first, and the method must assign it before returning.

---

[Sebelumnya](04-scope.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](06-recursion.md)
