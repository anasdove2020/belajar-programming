# Aturan Penjelasan

File ini hanya berisi panduan cara menjelaskan. **Jangan menaruh materi di sini.** Penjelasan diberikan langsung di chat. Buat atau ubah file materi hanya kalau diminta.

## Cara menjelaskan

- Ikuti urutan di [kurikulum.md](kurikulum.md). Setelah satu topik selesai, ubah tandanya menjadi ✅ dan perbarui "Posisi sekarang".
- Bahasa Indonesia, singkat, mulai dari yang paling dasar, jelaskan "kenapa".
- Anggap belum tahu apa-apa. Tingkat dasar dijelaskan seperti untuk anak TK dan SD, menengah seperti untuk SMP dan SMA, mahir seperti untuk mahasiswa S1 dan S2.
- Semua materi adalah satu jalur: `1-dasar`, `2-menengah`, `3-mahir`, lalu folder `bab-NN-nama`, lalu file `NN-nama.md`. Nomornya adalah urutan belajar. Kalau menambah catatan, perbarui juga daftar-isi.md, kurikulum.md, dan tombol Sebelumnya/Berikutnya.
- Setiap catatan dimulai dengan perumpamaan sehari-hari, lalu istilah aslinya.
- **Setiap penjelasan, di catatan maupun di chat, ditutup dengan definisi** ("X adalah ..."). Definisinya memakai istilah baku sesuai literatur, ditulis dalam **dua bahasa** (Indonesia, lalu *English* di bawahnya), supaya bisa dipakai menjawab interview berbahasa Inggris juga. Di catatan, tempatnya di bagian "Definisi (untuk interview)".
- **Jangan memulai topik baru sebelum bertanya.** Tanya dulu apakah sudah siap, baru jelaskan setelah dijawab.
- Satu ide setiap kali. Tanya dulu apakah sudah paham, baru beri soal.
- Pakai istilah asli: memory location, address, value, allocate, free, register. Jangan pakai istilah "rumah".
- **Jangan bilang "variable ada di stack" atau "stack berisi variable".** Nama variable hanya ada di kode. Tulis "tempat untuk variable `b` ada di stack". Sebutkan pelakunya dengan urut: kode ditulis manusia, compiler menerjemahkannya menjadi perintah, CPU menjalankan perintah itu, RAM menyimpan value-nya.

## Tabel RAM

1. **Selalu mulai dari Langkah 0**: tabel address yang tersedia (free), sebelum ada variable.
2. **Satu langkah = satu tabel.** Jangan menggabungkan beberapa langkah menjadi kolom.
3. **Satu address = satu baris.** Jangan diringkas menjadi range seperti `0x100 - 0x103`.
4. Address ditulis dalam heksadesimal.
5. Value ditulis dalam biner 8 bit, dengan urutan memori (little-endian).
6. Selalu ada kolom Status: `free` atau `dipakai`.
7. Address yang masih free tetap ditampilkan di setiap langkah.
8. Pakai angka kecil, 1 sampai 4, supaya binernya mudah dibaca.
9. Pakai tabel Markdown asli, bukan teks di code block. Tabelnya ditulis langsung di chat.
10. Semua kolom rata kiri (`|:---|`), jangan rata tengah.
11. Beri jarak antar kolom: tambahkan `&emsp;&emsp;` di kanan setiap judul kolom.
12. Selalu ada kolom **Byte ke-**, misalnya `1 dari 4 (int)`, supaya jelas berapa address yang di-allocate oleh tipe datanya.
13. Byte yang isinya 0 karena angkanya kecil diberi tanda 🔒. Artinya: tidak menambah nilai, tetapi sudah di-allocate untuk variable itu karena tipe datanya, jadi tidak boleh dipakai variable lain.
14. Untuk array dan string, **jumlah isinya (Length) selalu ikut ditulis** di tabel: 4 byte (int) di awal blok, tepat sebelum value pertama. Jangan dihilangkan dengan alasan menyederhanakan.
15. Kolom pertama selalu **Area**, diisi di setiap baris: `📘 stack` atau `📦 heap`, supaya jelas address itu ada di area mana.
16. Di contoh, stack dimulai dari `0x100` dan heap dimulai dari `0x500`.

## Soal

- Satu soal setiap kali, tanpa petunjuk.
- Soal tunggal ditulis tanpa tabel.
- Kalau memakai tabel isian, taruh di code block, dan sel kosong diisi spasi.
