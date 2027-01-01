# 21.4 Process di Mata Sistem Operasi

> **Ibaratnya:** Resep dan kegiatan memasak itu berbeda. Satu resep bisa dimasak di tiga dapur sekaligus.

|&emsp;&emsp; | Artinya |
|:---|:---|
| **Program** | file di disk, diam |
| **Process** | program yang sedang berjalan |

Membuka Notepad tiga kali bisa menghasilkan tiga process dari satu program.

## Yang dicatat sistem operasi

Untuk setiap process, ada catatannya:

| Catatan&emsp;&emsp; | Gunanya |
|:---|:---|
| nomor (PID) | membedakan process |
| page table | memori miliknya |
| daftar file yang dibuka | supaya bisa ditutup saat selesai |
| pemilik | menentukan hak akses |
| thread | jalur kerja di dalamnya |

```csharp
Console.WriteLine(Environment.ProcessId > 0);     // True, nomor process ini
```

## Keadaan sebuah thread

| Keadaan&emsp;&emsp; | Artinya |
|:---|:---|
| Running | sedang dikerjakan CPU |
| Ready | siap, menunggu giliran |
| Waiting | menunggu sesuatu, misalnya disk |

Sebagian besar thread di komputermu sedang **waiting**. Karena itu ratusan process bisa berjalan di beberapa core saja.

## Saat process selesai

Sistem operasi mengambil kembali semua memori dan menutup filenya, walaupun programnya berhenti karena error.

## Yang perlu diingat

- Process = program yang berjalan, lengkap dengan memorinya.

## Definisi (untuk interview)

- **Process** adalah program yang sedang berjalan, dengan ruang address, resource, dan minimal satu thread miliknya sendiri.
  - *English:* A **process** is a running program with its own address space, resources, and at least one thread.
- **PCB** (*Process Control Block*) adalah struktur data sistem operasi yang menyimpan informasi sebuah process.
  - *English:* A **PCB** (Process Control Block) is an operating system data structure that stores information about a process.

---

[Sebelumnya](03-driver.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](05-scheduler-dan-context-switch.md)
