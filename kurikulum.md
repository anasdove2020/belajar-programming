# Kurikulum: Dari Nol Sampai Advanced

Tujuannya **paham dasar programming**, bukan hafal C#. C# hanya alat untuk berlatih.

Ikuti urutannya dari atas, karena setiap level memakai level sebelumnya.

- ✅ sudah dipelajari
- 🟡 sudah dijelaskan, tetapi belum lengkap atau belum latihan
- ⬜ belum

**Posisi sekarang:** Level 2, topik Stack overflow.

| Level | Isi | Tingkat | Status |
|:---|:---|:---|:---|
| 0 | Angka di dalam komputer | Dasar | ✅ |
| 1 | Memori, CPU, dan tipe data | Dasar | ✅ |
| 2 | Memori program | Dasar | 🟡 |
| 3 | Menjalankan program sendiri | Dasar | ⬜ |
| 4 | Mengolah data | Dasar | 🟡 |
| 5 | Method | Dasar | 🟡 |
| 6 | Mencari kesalahan | Dasar | ⬜ |
| 7 | OOP | Menengah | 🟡 |
| 8 | Struktur data | Menengah | 🟡 |
| 9 | Algoritma | Menengah | ⬜ |
| 10 | C# untuk pekerjaan nyata | Menengah | ⬜ |
| 11 | Data dan dunia luar | Menengah | ⬜ |
| 12 | Kode yang baik | Menengah | ⬜ |
| 13 | Banyak pekerjaan sekaligus | Advanced | ⬜ |
| 14 | Performa dan memori | Advanced | ⬜ |
| 15 | Merancang sistem | Advanced | ⬜ |

---

# Tingkat Dasar

## Level 0: Angka di dalam komputer

- ✅ [Bit dan byte](01-bit-dan-byte.md)
- ✅ [Bilangan biner](02-bilangan-biner.md)
- ✅ [Bilangan minus](03-bilangan-minus.md)
- ✅ [Heksadesimal](04-heksadesimal.md)

## Level 1: Memori, CPU, dan tipe data

- ✅ [RAM dan memory location](05-ram-dan-memory-location.md)
- ✅ [Kabel alamat dan decoder](06-kabel-alamat-dan-decoder.md)
- ✅ [Cara CPU bekerja](07-cara-cpu-bekerja.md)
- ✅ [Variable](08-variable.md)
- ✅ [Tipe data](09-tipe-data.md): bilangan bulat, `float`, `double`, `decimal`, `char`, `string`, `bool`

## Level 2: Memori program

- ✅ [Array](20-array.md)
- ✅ [Value type dan reference type](21-value-type-dan-reference-type.md)
- ✅ [Stack dan heap](23-stack-dan-heap.md)
- ✅ [Stack pointer](24-stack-pointer.md)
- ✅ [Garbage collector](25-garbage-collector.md)
- ✅ [String di memori dan immutable](27-string-immutable.md)
- ✅ [Object di memori](30-isi-object-di-memori.md)
- ✅ [**`null`**](32-null.md): variable reference yang tidak menunjuk ke mana pun
- ✅ [**Method dan memori**](33-method-dan-memori.md): yang dikirim ke method itu value atau address?
- ⬜ [**Stack overflow**](34-stack-overflow.md): apa yang terjadi kalau stack penuh
- ⬜ [**`struct`**](35-struct.md): seperti class, tetapi value type

## Level 3: Menjalankan program sendiri

- ⬜ [Memasang .NET dan membuat program pertama](36-program-pertama.md)
- ⬜ [Build dan run](37-build-dan-run.md): dari kode sampai berjalan
- ⬜ [Menampilkan teks dan menerima ketikan](38-input-dan-output.md)
- ⬜ [Membaca pesan error dari compiler](39-membaca-pesan-error.md)
- ⬜ [Membuktikan sendiri materi Level 0 sampai 2](40-membuktikan-materi-memori.md)

## Level 4: Mengolah data

- ⬜ [Operator hitung](41-operator-hitung.md): `+ - * / %`, dan kenapa `5 / 2` hasilnya 2
- ⬜ [Konversi tipe](42-konversi-tipe.md): `double` ke `int`, tulisan ke angka
- 🟡 Pembanding: `>`, `<`, `==`, `!=` ([Bool](18-bool.md))
- 🟡 [`if`](19-if.md), belum latihan
- ⬜ [`else`, `else if`, dan `switch`](43-else-dan-switch.md)
- ⬜ [Logika](44-logika.md): `&&` (dan), `||` (atau), `!` (bukan)
- ⬜ [Perulangan](45-perulangan.md): `while`, `for`, `foreach`
- ⬜ [Menggabungkan perulangan dengan array](46-perulangan-dan-array.md)
- ⬜ [Mengolah tulisan](47-mengolah-tulisan.md): memotong, mencari, menggabungkan

**Latihan akhir:** program menghitung rata-rata nilai dan menentukan lulus atau tidak.

## Level 5: Method

- 🟡 [Apa itu method dan kenapa kode perlu dipecah](48-method.md)
- ⬜ [Parameter: mengirim data ke method](49-parameter.md)
- ⬜ [`return`: mengembalikan hasil](50-return.md)
- ⬜ [Scope: variable ini bisa dipakai di mana saja?](51-scope.md)
- ⬜ [`ref` dan `out`](52-ref-dan-out.md)
- ⬜ [Recursion: method yang memanggil dirinya sendiri](53-recursion.md)

## Level 6: Mencari kesalahan

- ⬜ [Beda error saat build, error saat jalan, dan hasil yang salah](54-jenis-kesalahan.md)
- ⬜ [Debugger: menjalankan program baris demi baris](55-debugger.md)
- ⬜ [Exception](56-exception.md): `try`, `catch`, dan `throw`

---

# Tingkat Menengah

## Level 7: OOP

- ✅ [Class dan object](29-class-dan-object.md)
- ✅ [Menyalin object](31-menyalin-object.md)
- ⬜ [Method di dalam class, dan `this`](57-method-di-dalam-class.md)
- ⬜ [Constructor: menyiapkan object saat dibuat](58-constructor.md)
- ⬜ [`static`: milik class, bukan milik object](59-static.md)
- ⬜ [**Encapsulation**](60-encapsulation.md): `private`, `public`, dan property
- ⬜ [**Inheritance**](61-inheritance.md): class yang mewarisi class lain
- ⬜ [**Polymorphism**](62-polymorphism.md): satu perintah, perilaku berbeda
- ⬜ [**Abstraction**](63-abstraction.md): abstract class dan interface
- ⬜ [Composition: object yang berisi object lain](64-composition.md), dan kapan lebih baik dari inheritance

**Latihan akhir:** program data siswa sederhana.

## Level 8: Struktur data

- ✅ [Array](20-array.md)
- ⬜ [Big O](65-big-o.md): mengukur kecepatan saat datanya membesar
- ⬜ [`List`: array yang bisa bertambah](66-list.md)
- ⬜ [Linked list](67-linked-list.md)
- ⬜ [Stack dan queue](68-stack-dan-queue.md) (stack di sini struktur data, mirip dengan stack di memori)
- ⬜ [Hash table](69-hash-table.md): `Dictionary` dan `HashSet`
- ⬜ [Tree dan binary search tree](70-tree.md)
- ⬜ [Heap / priority queue](71-priority-queue.md) (bukan heap di memori, hanya namanya yang sama)
- ⬜ [Graph](72-graph.md)

## Level 9: Algoritma

- ⬜ [Pencarian](73-pencarian.md): linear search dan binary search
- ⬜ [Pengurutan sederhana](74-pengurutan-sederhana.md): bubble, selection, insertion sort
- ⬜ [Pengurutan cepat](75-pengurutan-cepat.md): merge sort dan quick sort
- ⬜ [Menelusuri tree dan graph](76-bfs-dan-dfs.md): BFS dan DFS
- ⬜ [Pola pemecahan masalah](77-two-pointers-dan-sliding-window.md): two pointers, sliding window
- ⬜ [Dynamic programming](78-dynamic-programming.md)

## Level 10: C# untuk pekerjaan nyata

- ⬜ [Generic](79-generic.md): arti `<T>` di `List<T>`
- ⬜ [Enum dan record](80-enum-dan-record.md)
- ⬜ [Delegate dan lambda](81-delegate-dan-lambda.md): method yang disimpan di variable
- ⬜ [Event](82-event.md)
- ⬜ [LINQ](83-linq.md): menyaring dan mengolah kumpulan data
- ⬜ [Nullable](84-nullable.md): `int?` dan pemeriksaan `null`

## Level 11: Data dan dunia luar

- ⬜ [Membaca dan menulis file](85-file.md)
- ⬜ [JSON](86-json.md)
- ⬜ [Database dan SQL](87-database-dan-sql.md)
- ⬜ [Menghubungkan C# dengan database](88-csharp-dengan-database.md)
- ⬜ [HTTP dan API](89-http-dan-api.md): bagaimana program saling berbicara
- ⬜ [Membuat web API sederhana](90-web-api-sederhana.md)

## Level 12: Kode yang baik

- ⬜ [Git](91-git.md): menyimpan riwayat perubahan
- ⬜ [Memberi nama dan merapikan kode](92-kode-yang-rapi.md)
- ⬜ [Unit test](93-unit-test.md): menguji kode dengan kode
- ⬜ [Prinsip SOLID](94-solid.md)
- ⬜ [Dependency injection](95-dependency-injection.md)
- ⬜ [Design pattern yang umum](96-design-pattern.md)

**Latihan akhir:** aplikasi kecil yang lengkap, dengan database, API, dan test.

---

# Tingkat Advanced

## Level 13: Banyak pekerjaan sekaligus

- ⬜ [Process dan thread](97-process-dan-thread.md)
- ⬜ [`async` dan `await`](98-async-dan-await.md)
- ⬜ [Race condition](99-race-condition.md): dua thread mengubah data yang sama
- ⬜ [Lock dan deadlock](100-lock-dan-deadlock.md)

## Level 14: Performa dan memori

- ⬜ [CPU cache](101-cpu-cache.md): kenapa data yang berjejer lebih cepat
- ⬜ [Boxing dan unboxing](102-boxing.md)
- ⬜ [Garbage collector lebih dalam](103-gc-generasi.md): generasi 0, 1, dan 2
- ⬜ [`IDisposable` dan `using`](104-idisposable-dan-using.md)
- ⬜ [`Span<T>` dan mengurangi allocation](105-span.md)
- ⬜ [Mengukur performa](106-mengukur-performa.md): benchmark dan profiler
- ⬜ [IL dan JIT compiler](107-il-dan-jit.md)

## Level 15: Merancang sistem

- ⬜ [Arsitektur aplikasi](108-arsitektur-aplikasi.md): membagi kode menjadi lapisan
- ⬜ [Database lebih dalam](109-index-dan-transaction.md): index dan transaction
- ⬜ [Caching](110-caching.md)
- ⬜ [Keamanan](111-keamanan.md): login, hak akses, dan serangan umum
- ⬜ [Message queue](112-message-queue.md)
- ⬜ [Merancang sistem untuk banyak pengguna](113-sistem-untuk-banyak-pengguna.md)
- ⬜ [Deploy, CI/CD, dan memantau aplikasi](114-deploy-dan-pemantauan.md)

---

## Cara memakai kurikulum ini

1. Selesaikan **Level 2 sampai 6** berurutan. Ini fondasinya.
2. **Level 7 dan 8** boleh berselang-seling.
3. **Level 13 sampai 15** tidak perlu dikejar. Pelajari saat sudah pernah membuat program nyata.
4. Pindah topik hanya kalau sudah paham **dan** sudah bisa mengerjakan latihannya.

[Daftar isi catatan](daftar-isi.md)
