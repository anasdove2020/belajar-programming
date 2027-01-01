# 23.2 Branch Prediction

> **Ibaratnya:** Kasir warung yang hafal langganannya. Sebelum kamu bicara, kopinya sudah dibuat. Kalau tebakannya benar, cepat. Kalau salah, dibuang dan dibuat ulang.

Saat bertemu `if`, CPU belum tahu akan lompat atau tidak, padahal pipeline harus terus diisi. Jadi CPU **menebak**.

| Tebakan&emsp;&emsp; | Akibatnya |
|:---|:---|
| benar | tidak ada waktu terbuang |
| salah | pekerjaan yang terlanjur dibuang, rugi sekitar 10 sampai 20 detak |

## Dari mana tebakannya?

Dari **riwayat**. Kalau selama ini selalu lompat, kemungkinan besar akan lompat lagi. Pada kode biasa, tebakannya sering benar di atas 90%.

## Akibatnya pada kode

```csharp
foreach (int n in data)
{
    if (n >= 128) total += n;
}
```

Kalau `data` **terurut**, jawabannya: tidak, tidak, tidak, lalu ya, ya, ya. Mudah ditebak. Kalau **acak**, tebakannya sering salah, dan kode yang sama bisa jauh lebih lambat.

Kadang compiler menghindarinya dengan perintah yang memilih tanpa melompat. Ini hasil asli .NET untuk `if (a > 3) return 1; return 2;`:

```
mov    eax, 2
mov    edx, 1
cmp    ecx, 3
cmovg  eax, edx      ; kalau lebih besar, salin 1 ke eax
ret
```

Tidak ada lompatan sama sekali, jadi tidak ada yang perlu ditebak.

## Yang perlu diingat

- CPU menebak arah `if` dari riwayatnya.
- Pola yang teratur lebih cepat daripada pola acak.

## Definisi (untuk interview)

- **Branch prediction** adalah teknik CPU menebak hasil percabangan sebelum hasilnya diketahui, supaya pipeline tetap terisi.
  - *English:* **Branch prediction** is a technique in which the CPU guesses the outcome of a branch before it is known, to keep the pipeline full.
- **Branch misprediction** adalah tebakan yang salah, sehingga pekerjaan yang terlanjur dimulai harus dibuang.
  - *English:* A **branch misprediction** is a wrong guess, which means the work already started must be discarded.

---

[Sebelumnya](01-pipeline.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](03-superscalar-dan-out-of-order.md)
