# 19.5 IL dan JIT

Kode C# diterjemahkan **dua kali**.

```
Program.cs  -- compiler C# -->  IL (file .dll)  -- JIT -->  kode mesin
              saat build                        saat program berjalan
```

- **IL** (Intermediate Language): bahasa tengah, belum bisa dijalankan CPU secara langsung.
- **JIT** (Just In Time): menerjemahkan IL menjadi kode mesin, biasanya saat method **pertama kali dipanggil**.

## Contoh IL

`a + b` kira-kira menjadi:

```
ldloc.0      // ambil a
ldloc.1      // ambil b
add          // jumlahkan
```

## Kenapa dua tahap?

File `.dll` yang sama bisa dipakai di Windows, Linux, dan Mac, dengan CPU berbeda. JIT membuat kode mesin yang cocok untuk CPU tempat program itu berjalan.

## Tiered compilation

1. Pertama kali: diterjemahkan cepat, hasilnya belum optimal.
2. Kalau method sering dipanggil: diterjemahkan ulang dengan lebih optimal.

Karena itu program .NET bisa menjadi lebih cepat setelah berjalan sebentar.

## Apa yang dioptimalkan?

- **Inlining:** isi method kecil langsung ditempel ke pemanggilnya.
- Variable disimpan di **register**, bukan di stack.
- Pemeriksaan batas array dihilangkan kalau pasti aman.

Jadi letak variable di stack yang kita pelajari adalah gambaran dasarnya. Dalam kenyataan, JIT bisa menaruhnya di register.

## Native AOT

Pilihan lain: semuanya langsung menjadi kode mesin saat publish. Mulainya lebih cepat, tetapi hasilnya hanya untuk satu jenis sistem.

## Yang perlu diingat

- Compiler C# membuat IL. JIT membuat kode mesin.

## Definisi (untuk interview)

- **IL** (*Intermediate Language*, juga disebut CIL) adalah kode perantara hasil compiler C# yang tidak bergantung pada jenis CPU.
  - *English:* **IL** (Intermediate Language, also called CIL) is the CPU-independent intermediate code produced by the C# compiler.
- **JIT compiler** (*Just-In-Time*) adalah compiler yang menerjemahkan IL menjadi kode mesin saat program berjalan.
  - *English:* A **JIT compiler** (Just-In-Time) translates IL into machine code while the program is running.
- **AOT** (*Ahead-Of-Time*) adalah menerjemahkan ke kode mesin sebelum program dijalankan.
  - *English:* **AOT** (Ahead-Of-Time) compilation translates code into machine code before the program runs.

---

[Sebelumnya](04-compiler-dan-interpreter.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](06-dari-kode-sampai-exe.md)
