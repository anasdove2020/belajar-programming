# 22.2 Async dan Await

Banyak pekerjaan isinya **menunggu**: jaringan, file, database. Selama menunggu, thread tidak perlu ikut diam.

Seperti di restoran: setelah memberi pesanan ke dapur, pelayan melayani meja lain, bukan berdiri menunggu di dapur.

```csharp
Console.WriteLine("mulai");
string hasil = await AmbilData();
Console.WriteLine(hasil);

async Task<string> AmbilData()
{
    await Task.Delay(100);         // pura-pura menunggu jaringan
    return "data";
}
```

| Kata&emsp;&emsp; | Artinya |
|:---|:---|
| `async` | method ini boleh memakai `await` |
| `await` | tunggu hasilnya, tetapi lepaskan thread-nya |
| `Task` | pekerjaan yang akan selesai nanti |
| `Task<string>` | sama, dan akan menghasilkan `string` |

## Menunggu beberapa sekaligus

```csharp
var jam = System.Diagnostics.Stopwatch.StartNew();
await Task.WhenAll(Task.Delay(300), Task.Delay(300));
Console.WriteLine(jam.ElapsedMilliseconds < 550);     // True, bukan 600
```

## Async bukan berarti thread baru

`await` untuk jaringan atau file tidak membutuhkan thread yang menunggu. Untuk **perhitungan berat**, barulah dipakai `Task.Run`, yang memindahkannya ke thread lain.

## Kesalahan umum

- Lupa menulis `await`: program lanjut sebelum pekerjaannya selesai, dan error-nya bisa tidak terlihat.
- Memakai `.Result` atau `.Wait()`: thread kembali diam, bahkan bisa macet.
- Memakai `async void`: error-nya tidak bisa ditangkap pemanggilnya. Pakai `async Task`, kecuali untuk event.

## Yang perlu diingat

- Async tidak membuat satu pekerjaan lebih cepat. Async membuat thread tidak terbuang.

## Definisi (untuk interview)

- **Asynchronous programming** adalah cara menulis program supaya operasi yang menunggu, misalnya jaringan, tidak menahan thread.
  - *English:* **Asynchronous programming** is a way of writing programs so that waiting operations, such as network calls, do not block a thread.
- **async/await** adalah fitur C# yang membuat method bisa berhenti sementara di `await` dan dilanjutkan saat operasinya selesai.
  - *English:* **async/await** is a C# feature that lets a method pause at an `await` and resume when the operation completes.
- **Concurrency** adalah menangani banyak tugas dalam rentang waktu yang sama. **Parallelism** adalah mengerjakan banyak tugas tepat bersamaan.
  - *English:* **Concurrency** is dealing with many tasks over the same period of time. **Parallelism** is executing many tasks at exactly the same time.

---

[Sebelumnya](01-process-dan-thread.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](03-race-condition.md)
