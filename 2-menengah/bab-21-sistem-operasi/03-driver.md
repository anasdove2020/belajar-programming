# 21.3 Driver

> **Ibaratnya:** Colokan di setiap negara berbeda. Driver seperti adaptornya.

Ada ribuan merek printer, dan masing-masing punya perintah sendiri. Windows tidak mungkin hafal semuanya.

Jadi pembuat alat menyediakan **driver**: software yang mengerti cara berbicara dengan alat itu.

```
aplikasi  -->  sistem operasi  -->  driver  -->  alat
"cetak ini"                        "panaskan, putar kertas, ..."
```

## Kenapa berguna?

Sistem operasi menentukan bentuk perintah yang sama untuk semua printer, misalnya "cetak halaman". Setiap driver mengisi caranya sendiri.

Di C#, ide ini sama dengan **interface**: satu bentuk, banyak isi.

## Kenapa driver bisa membuat layar biru?

Banyak driver berjalan di **kernel mode**, jadi kesalahannya bisa merusak seluruh sistem. Karena itu Windows meminta driver yang punya tanda tangan digital.

## Yang perlu diingat

- Driver = penerjemah antara sistem operasi dan satu alat.

## Definisi (untuk interview)

- **Device driver** adalah software yang mengendalikan perangkat hardware tertentu dan menyediakan antarmuka standar untuk sistem operasi.
  - *English:* A **device driver** is software that controls a specific hardware device and provides a standard interface to the operating system.

---

[Sebelumnya](02-interrupt.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](04-process-di-sistem-operasi.md)
