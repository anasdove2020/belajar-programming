# 15.5 HTTP dan API

Dua program di komputer berbeda berbicara dengan mengirim byte lewat jaringan. **HTTP** adalah aturan bentuk pesannya.

```
client  -- request  -->  server
client  <-- response --  server
```

- **Client:** yang meminta, misalnya browser.
- **Server:** yang menunggu dan menjawab.
- **API:** daftar permintaan yang bisa dijawab server.

## Isi request

| Method&emsp;&emsp; | Gunanya |
|:---|:---|
| GET | mengambil data |
| POST | membuat data baru |
| PUT | mengganti data |
| DELETE | menghapus data |

Contoh: `GET /siswa/1` artinya "minta siswa nomor 1".

## Isi response

Ada **status code** dan isinya, biasanya JSON.

| Kode&emsp;&emsp; | Artinya |
|:---|:---|
| 200 | berhasil |
| 201 | berhasil dibuat |
| 400 | permintaannya salah |
| 401 | belum login |
| 403 | tidak punya hak |
| 404 | tidak ditemukan |
| 500 | server bermasalah |

Angka 4xx: salah di client. Angka 5xx: salah di server.

## Meminta dari C#

```csharp
using var http = new HttpClient();
string json = await http.GetStringAsync("https://example.com/siswa/1");
Console.WriteLine(json);
```

Alamat di atas hanya contoh. Arti `await` ada di [async dan await](../../3-mahir/bab-22-banyak-pekerjaan/02-async-dan-await.md).

## Yang perlu diingat

- HTTP tidak mengingat permintaan sebelumnya. Setiap request harus lengkap.
- **HTTPS** adalah HTTP yang disandikan, supaya tidak bisa dibaca di tengah jalan.

## Definisi (untuk interview)

- **HTTP** (*Hypertext Transfer Protocol*) adalah protokol request-response yang *stateless* untuk komunikasi client dan server di web.
  - *English:* **HTTP** (Hypertext Transfer Protocol) is a stateless request-response protocol for communication between clients and servers on the web.
- **API** (*Application Programming Interface*) adalah kontrak yang menentukan cara sebuah software dipakai oleh software lain.
  - *English:* An **API** (Application Programming Interface) is a contract that defines how one piece of software can be used by another.
- **HTTPS** adalah HTTP yang dilindungi enkripsi TLS.
  - *English:* **HTTPS** is HTTP protected with TLS encryption.

---

[Sebelumnya](04-csharp-dengan-database.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](06-web-api-sederhana.md)
