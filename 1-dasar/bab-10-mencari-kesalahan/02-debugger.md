# 10.2 Debugger

> **Ibaratnya:** Seperti memutar video pelan-pelan untuk mencari kapan gelasnya jatuh.

**Debugger** menghentikan program di tengah jalan, supaya kamu bisa melihat isi setiap variable.

## Istilahnya

| Istilah&emsp;&emsp; | Artinya |
|:---|:---|
| Breakpoint | tanda "berhenti di baris ini" |
| Step over | jalankan baris ini, lanjut ke berikutnya |
| Step into | masuk ke dalam method yang dipanggil |
| Step out | selesaikan method ini, kembali ke pemanggil |
| Call stack | daftar method yang sedang berjalan |

## Di VS Code

Butuh extension C# dari Microsoft.

1. Klik di kiri nomor baris. Muncul titik merah, itulah breakpoint.
2. Tekan **F5** untuk menjalankan.
3. Program berhenti di titik merah. Lihat isi variable di panel kiri.
4. Tekan **F10** untuk step over, **F11** untuk step into.
5. Tekan **F5** lagi untuk melanjutkan.

## Hubungannya dengan materi memori

Panel **call stack** menunjukkan isi stack: method paling atas adalah yang sedang berjalan, dan di bawahnya yang menunggu.

## Yang perlu diingat

- Jangan menebak. Berhentikan program dan lihat isinya.
- Untuk pemeriksaan cepat, `Console.WriteLine` juga boleh.

## Definisi (untuk interview)

- **Debugging** adalah proses mencari dan memperbaiki penyebab bug.
  - *English:* **Debugging** is the process of finding and fixing the cause of a bug.
- **Debugger** adalah alat untuk menghentikan program di titik tertentu, menjalankannya selangkah demi selangkah, dan memeriksa isinya.
  - *English:* A **debugger** is a tool for pausing a program at a chosen point, running it step by step, and inspecting its state.
- **Breakpoint** adalah titik yang ditandai agar program berhenti sementara di sana.
  - *English:* A **breakpoint** is a marked point where the program pauses.

---

[Sebelumnya](01-jenis-kesalahan.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](03-exception.md)
