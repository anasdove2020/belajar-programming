# 4.6 Perintah Juga Berupa Bit

RAM hanya bisa menyimpan bit. Program harus masuk ke RAM. Jadi **perintah juga harus berupa bit**.

Caranya sama seperti huruf: setiap jenis perintah diberi **nomor**. Nomor ini namanya **opcode**.

Ini nomor buatan supaya mudah. CPU asli memakai nomor lain:

| Nomor&emsp;&emsp; | Artinya |
|:---|:---|
| 1 | ambil dari RAM ke register |
| 2 | tambah register dengan sebuah angka |
| 3 | simpan register ke RAM |

Jadi "tambah 2" ditulis `2 2`: nomor perintahnya, lalu angkanya.

| Area&emsp;&emsp; | Address&emsp;&emsp; | Value&emsp;&emsp; | Artinya |
|:---|:---|:---|:---|
| 📕 kode | `0x10` | `00000010` | perintah nomor 2: tambah |
| 📕 kode | `0x11` | `00000010` | angka yang ditambahkan: 2 |

Lihat, kedua value itu **sama persis**, tetapi artinya berbeda.

## Dari mana CPU tahu mana perintah, mana angka?

Dari urutannya. CPU tahu bahwa setelah perintah "tambah", byte berikutnya adalah angkanya.

## Disimpan di mana?

Di area sendiri, yaitu area **kode**. Bukan di stack dan bukan di heap. Setiap perintah punya address, sama seperti data.

## Yang perlu diingat

- Setiap jenis perintah punya nomor.
- Perintah disimpan di RAM dan punya address.

## Definisi (untuk interview)

- **Opcode** (*operation code*) adalah bagian instruksi yang menentukan operasi apa yang dikerjakan.
  - *English:* An **opcode** (operation code) is the part of an instruction that specifies which operation to perform.
- **Stored-program concept** adalah rancangan komputer yang menyimpan instruksi program di memori, sama seperti data. Ini dasar dari arsitektur von Neumann.
  - *English:* The **stored-program concept** is a computer design in which program instructions are stored in memory, just like data. It is the basis of the von Neumann architecture.

---

[Sebelumnya](05-alu-dan-control-unit.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](07-program-counter.md)
