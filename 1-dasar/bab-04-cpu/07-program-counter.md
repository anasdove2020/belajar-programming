# 4.7 Program Counter

Saat membaca buku, kamu memakai jari untuk menunjuk baris yang sedang dibaca, supaya tidak tersesat.

CPU juga punya jari penunjuk. Namanya **program counter**: register khusus yang isinya **address perintah berikutnya**.

(Supaya mudah, satu perintah saya anggap 1 byte.)

| Area&emsp;&emsp; | Address&emsp;&emsp; | Perintahnya |
|:---|:---|:---|
| 📕 kode | `0x10` | ambil `a` ke register |
| 📕 kode | `0x11` | tambah 2 |
| 📕 kode | `0x12` | simpan ke `b` |

| Langkah&emsp;&emsp; | Program counter&emsp;&emsp; | CPU mengerjakan&emsp;&emsp; | Lalu menjadi |
|:---|:---|:---|:---|
| 1 | `0x10` | ambil `a` ke register | `0x11` |
| 2 | `0x11` | tambah 2 | `0x12` |
| 3 | `0x12` | simpan ke `b` | `0x13` |

## Bisa melompat

Biasanya program counter maju ke perintah berikutnya. Tetapi isinya juga bisa **diganti** dengan address lain. Artinya CPU lanjut dari tempat lain. Itulah yang disebut **melompat**.

CPU-nya tidak ke mana-mana. Yang berubah hanya isi penunjuknya.

## Yang perlu diingat

- Program counter = penunjuk perintah berikutnya.
- Isinya address, bukan perintahnya.
- Mengganti isinya = melompat.

## Definisi (untuk interview)

- **Program counter** (*instruction pointer*) adalah register yang menyimpan address instruksi berikutnya yang akan dijalankan.
  - *English:* The **program counter** (instruction pointer) is a register that holds the address of the next instruction to be executed.

---

[Sebelumnya](06-perintah-juga-bit.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](08-fetch-decode-execute.md)
