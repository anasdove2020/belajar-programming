# 27.4 Keamanan

Aturan pertama: **jangan percaya data dari luar**.

## Dua istilah yang mirip

- **Authentication:** kamu siapa? (login)
- **Authorization:** kamu boleh apa? (hak akses)

## Menyimpan password

Jangan disimpan apa adanya. Simpan hasil **hash**, yang tidak bisa dikembalikan menjadi password.

- Pakai yang sengaja lambat: Argon2, bcrypt, atau PBKDF2. Jangan MD5 atau SHA-256 biasa.
- Tambahkan **salt**, yaitu data acak yang berbeda untuk setiap pengguna, supaya password yang sama menghasilkan hash yang berbeda.

Paling aman: pakai yang sudah jadi, seperti ASP.NET Core Identity.

## Serangan umum

| Serangan&emsp;&emsp; | Artinya&emsp;&emsp; | Pencegahan |
|:---|:---|:---|
| SQL injection | ketikan menjadi perintah SQL | parameter |
| XSS | ketikan menjadi script di halaman | tampilkan sebagai teks (encode) |
| CSRF | situs lain mengirim permintaan atas namamu | token anti-CSRF, cookie SameSite |
| Akses data orang lain | mengganti `/pesanan/1` menjadi `/pesanan/2` | periksa pemiliknya di server |
| Tebak password | mencoba terus-menerus | batasi percobaan, login dua langkah |

## Kebiasaan baik

- Selalu HTTPS.
- Password dan kunci rahasia tidak ditulis di kode atau Git.
- Beri hak akses sesedikit mungkin.
- Perbarui paket yang dipakai.
- Pesan error untuk pengguna jangan membocorkan isi sistem.

## Yang perlu diingat

- Pemeriksaan di browser hanya untuk kenyamanan. Yang menentukan adalah pemeriksaan di **server**.
- Jangan membuat algoritma enkripsi sendiri.

## Definisi (untuk interview)

- **Authentication** adalah memastikan siapa penggunanya. **Authorization** adalah menentukan apa yang boleh dilakukannya.
  - *English:* **Authentication** verifies who the user is. **Authorization** determines what the user is allowed to do.
- **Hashing** adalah mengubah data menjadi nilai berukuran tetap yang tidak dirancang untuk dikembalikan. **Encryption** adalah menyandikan data yang bisa dibuka lagi dengan kunci.
  - *English:* **Hashing** converts data into a fixed-size value that is not designed to be reversed. **Encryption** encodes data so that it can be recovered with a key.

---

[Sebelumnya](03-caching.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](05-message-queue.md)
