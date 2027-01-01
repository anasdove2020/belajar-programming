# 17.4 Cara Rangkaian Mengingat Satu Bit

> **Ibaratnya:** Saklar lampu di dinding. Setelah ditekan lalu dilepas, posisinya tetap. Saklar itu "ingat".

Gerbang logika langsung lupa: masukannya berubah, hasilnya berubah. Lalu bagaimana register bisa menyimpan?

## Triknya: hasilnya dikembalikan ke masukan

Dua gerbang dipasang saling memberi masukan, sehingga saling menjaga:

```
gerbang 1  -->  gerbang 2
    ^               |
    +---------------+
```

Selama listriknya ada, isinya bertahan. Rangkaian ini namanya **latch**.

| Perintah&emsp;&emsp; | Isinya menjadi |
|:---|:---|
| set | 1 |
| reset | 0 |
| tidak ada | tetap seperti sebelumnya |

## Ditambah clock

Kalau latch digabung dengan detak **clock**, isinya hanya berubah pada saat detak. Namanya **flip-flop**. Jadi semua bagian CPU berganti isi secara teratur.

| Gabungan&emsp;&emsp; | Menjadi |
|:---|:---|
| 1 flip-flop | 1 bit |
| 32 flip-flop | register untuk satu `int` |

## Kenapa hilang saat listrik mati?

Karena yang menjaga isinya adalah listrik yang berputar tadi. Tidak ada listrik, tidak ada yang menjaga.

## Yang perlu diingat

- Ingatan dibuat dengan mengembalikan hasil ke masukan.
- Register dibuat dari rangkaian seperti ini.

## Definisi (untuk interview)

- **Flip-flop** adalah rangkaian dengan dua keadaan stabil yang menyimpan satu bit dan berubah mengikuti sinyal clock. **Latch** serupa, tetapi berubah selama sinyal pengaktifnya menyala.
  - *English:* A **flip-flop** is a circuit with two stable states that stores one bit and changes on a clock signal. A **latch** is similar, but it can change for as long as its enable signal is active.
- **Sequential logic** adalah rangkaian yang output-nya bergantung pada input sekarang dan keadaan sebelumnya.
  - *English:* **Sequential logic** is a circuit whose output depends on both the current inputs and the previous state.

---

[Sebelumnya](03-adder.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](05-motherboard-dan-bus.md)
