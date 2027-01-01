# 4.8 Fetch, Decode, Execute

Semua yang sudah kita pelajari bertemu di sini. Untuk **setiap** perintah, CPU melakukan tiga hal:

| Urutan&emsp;&emsp; | Nama&emsp;&emsp; | Artinya&emsp;&emsp; | Ibaratnya koki |
|:---|:---|:---|:---|
| 1 | **Fetch** | ambil perintah dari RAM | membaca satu baris resep |
| 2 | **Decode** | pahami perintahnya | "oh, disuruh mengaduk" |
| 3 | **Execute** | kerjakan | mengaduk |

Setelah itu kembali ke nomor 1 untuk perintah berikutnya.

## Contoh satu perintah: "tambah 2"

Program counter berisi `0x11`, dan register berisi 1.

| Tahap&emsp;&emsp; | Yang terjadi&emsp;&emsp; | Bagian yang bekerja |
|:---|:---|:---|
| Fetch | ambil perintah di `0x11` | program counter dan RAM |
| | program counter menjadi `0x12` | program counter |
| Decode | "ini perintah tambah, angkanya 2" | control unit |
| Execute | 1 + 2 = 3, disimpan ke register | ALU dan register |

Putaran ini berjalan miliaran kali setiap detik, dari komputer menyala sampai dimatikan.

## Yang perlu diingat

- Ambil, pahami, kerjakan, ulangi.
- Semua program, sebesar apa pun, dijalankan dengan cara ini.

## Definisi (untuk interview)

- **Instruction cycle** (*fetch-decode-execute cycle*) adalah siklus dasar CPU: mengambil instruksi dari memori, menerjemahkannya, lalu menjalankannya, dan diulang terus.
  - *English:* The **instruction cycle** (fetch-decode-execute cycle) is the basic cycle of a CPU: it fetches an instruction from memory, decodes it, executes it, and repeats.

---

[Sebelumnya](07-program-counter.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](09-cara-cpu-memilih.md)
