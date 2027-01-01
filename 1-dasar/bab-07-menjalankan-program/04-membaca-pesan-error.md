# 7.4 Membaca Pesan Error

> **Ibaratnya:** Seperti guru yang melingkari jawaban salah. Ia memberi tahu letaknya, supaya kamu bisa memperbaiki.

Pesan error terlihat menakutkan, tetapi isinya petunjuk.

```csharp
int umur = "empat";
```

Hasilnya kira-kira begini:

```
Program.cs(1,12): error CS0029: Cannot implicitly convert type 'string' to 'int'
```

| Bagian&emsp;&emsp; | Artinya |
|:---|:---|
| `Program.cs` | nama file |
| `(1,12)` | baris 1, karakter ke-12 |
| `error CS0029` | kode error, bisa dicari di internet |
| sisanya | penjelasan: string tidak bisa dijadikan int |

## Error yang sering ditemui

| Kode&emsp;&emsp; | Artinya&emsp;&emsp; | Biasanya karena |
|:---|:---|:---|
| CS1002 | `;` kurang | lupa titik koma |
| CS0103 | nama tidak dikenal | salah ketik, atau belum dibuat |
| CS0029 | tipe tidak cocok | mengisi `int` dengan `string` |
| CS0165 | variable belum diisi | lupa memberi nilai awal |

## Cara menghadapinya

1. Baca error yang **paling atas** dulu. Yang di bawah sering hanya akibatnya.
2. Buka baris yang disebut. Kalau terlihat benar, periksa baris di atasnya.
3. Perbaiki satu, lalu build lagi.

Warning berbeda dari error: program tetap jalan, tetapi ada yang perlu diperiksa.

## Yang perlu diingat

- Pesan error memberi tahu file, baris, dan sebabnya.
- Mulai dari yang paling atas.

## Definisi (untuk interview)

- **Stack trace** adalah daftar pemanggilan method yang sedang aktif saat error terjadi, dipakai untuk menemukan lokasi dan asal kesalahan.
  - *English:* A **stack trace** is a list of the method calls that were active when an error occurred, used to find where the error came from.

---

[Sebelumnya](03-input-dan-output.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](05-membuktikan-materi-memori.md)
