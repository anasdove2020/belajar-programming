# 6.4 Stack dan Heap

> **Ibaratnya:** Stack seperti tumpukan piring: yang terakhir ditaruh, pertama diambil. Heap seperti gudang besar: barang ditaruh di mana saja yang cukup.

**Stack** dan **heap** adalah dua area di RAM yang dipakai program. Memory location-nya sama saja, yang berbeda hanya cara memakainya.

| &emsp;&emsp; | Stack&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; | Heap |
|:---|:---|:---|
| Isinya | tempat untuk variable di dalam method | isi array, isi string, object |
| Ukuran datanya | sudah pasti | bebas |
| Penempatan | berurutan, seperti tumpukan | di mana saja yang free |
| Dibersihkan | langsung, saat method selesai | nanti, oleh garbage collector |

## Nama variable tidak ada di RAM

Nama seperti `umur` hanya ada di kode. Di RAM hanya ada address dan value.

| Urutan&emsp;&emsp; | Siapa&emsp;&emsp; | Yang dikerjakan untuk `int umur = 4;` |
|:---|:---|:---|
| 1 | kamu | menulis kode dengan nama `umur` |
| 2 | compiler | menerjemahkannya menjadi perintah "simpan 4 di tempat ini" |
| 3 | CPU | menjalankan perintah itu |
| 4 | RAM | menyimpan value 4 |

Jadi "`umur` ada di stack" adalah cara singkat untuk berkata "**tempat untuk** `umur` ada di stack".

## Contoh

```csharp
int umur = 4;
int[] x = { 1, 2 };
```

| Yang disimpan&emsp;&emsp;&emsp;&emsp; | Area&emsp;&emsp; | Ukuran |
|:---|:---|:---|
| `umur`, isinya 4 | stack | 4 byte |
| `x`, isinya address | stack | 8 byte |
| Length, 1, dan 2 | heap | 12 byte |

Jadi `x` ada di **stack**, sedangkan yang ditunjuknya ada di **heap**.

## Siapa yang mengatur?

RAM tidak tahu apa-apa soal stack dan heap. Yang mengatur adalah software:

| Siapa&emsp;&emsp;&emsp;&emsp; | Tugasnya |
|:---|:---|
| Sistem operasi | memberi program area memori |
| .NET | mengelola heap, termasuk garbage collector |
| Compiler | membuat perintah yang menaruh data di stack atau heap |

## Contoh pembagian RAM

RAM kecil 128 byte, dibagi rata menjadi 4 area (angka buatan):

| Mulai dari&emsp;&emsp; | Ukuran&emsp;&emsp; | Dipakai untuk |
|:---|:---|:---|
| `0x00` | 32 byte | sistem operasi |
| `0x20` | 32 byte | perintah program |
| `0x40` | 32 byte | stack |
| `0x60` | 32 byte | heap |

Di komputer asli tidak dibagi rata. Stack di Windows biasanya 1 MB, sedangkan heap membesar sesuai kebutuhan.

## Yang perlu diingat

- Stack berisi tempat untuk variable di dalam method. Heap berisi object, yang ukurannya bebas.
- Keduanya hanya pembagian area di RAM yang sama.

## Definisi (untuk interview)

- **Stack** adalah area memori yang bekerja secara LIFO (*Last In, First Out*) untuk menyimpan data pemanggilan method, seperti variable lokal dan return address. Tempatnya dibebaskan otomatis saat method selesai. Setiap thread punya stack sendiri.
  - *English:* The **stack** is a region of memory that works in LIFO (Last In, First Out) order and stores method call data, such as local variables and return addresses. Its space is freed automatically when the method returns. Each thread has its own stack.
- **Heap** adalah area memori untuk alokasi dinamis, tempat menyimpan object yang umurnya tidak terikat pada satu method. Di .NET, heap dikelola oleh garbage collector dan dipakai bersama oleh semua thread.
  - *English:* The **heap** is a region of memory for dynamic allocation, used for objects whose lifetime is not tied to a single method. In .NET, the heap is managed by the garbage collector and shared by all threads.

---

[Sebelumnya](03-kenapa-array-menyimpan-address.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](05-stack-pointer.md)
