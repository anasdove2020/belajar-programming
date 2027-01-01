# 7.2 Build dan Run

> **Ibaratnya:** Build seperti menerjemahkan resep. Run seperti memasaknya.

Dari kode sampai berjalan, ada beberapa tahap:

```
Program.cs  --build-->  Latihan.dll  --run-->  JIT  -->  CPU
(kode C#)               (bahasa perantara)     (perintah CPU)
```

| Tahap&emsp;&emsp; | Perintah&emsp;&emsp; | Yang terjadi |
|:---|:---|:---|
| Build | `dotnet build` | kode diperiksa, lalu diterjemahkan ke bahasa perantara |
| Run | `dotnet run` | build kalau ada perubahan, lalu dijalankan |

## Kalau build gagal

Program tidak dijalankan. Perbaiki dulu error-nya. Ini menguntungkan, karena banyak kesalahan ketahuan sebelum program dipakai orang.

## Debug dan Release

| Mode&emsp;&emsp; | Untuk&emsp;&emsp; | Perintah |
|:---|:---|:---|
| Debug | saat menulis dan mencari kesalahan | `dotnet build` |
| Release | saat program siap dipakai, lebih cepat | `dotnet build -c Release` |

## Yang perlu diingat

- Build = menerjemahkan. Run = menjalankan.
- Setelah kode diubah, program harus di-build lagi. `dotnet run` melakukannya otomatis.

## Definisi (untuk interview)

- **Build** adalah proses mengubah source code menjadi hasil yang siap dijalankan, termasuk kompilasi dan pengumpulan dependency.
  - *English:* A **build** is the process of turning source code into a runnable result, including compilation and gathering dependencies.
- **Runtime** adalah lingkungan yang menjalankan program. Di .NET namanya CLR (*Common Language Runtime*), yang mengurus antara lain JIT dan garbage collector.
  - *English:* A **runtime** is the environment that executes a program. In .NET, it is the CLR (Common Language Runtime), which handles JIT compilation and garbage collection, among other things.

---

[Sebelumnya](01-program-pertama.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](03-input-dan-output.md)
