# 20.5 Virtual Memory

> **Ibaratnya:** Nomor kamar hotel. Setiap hotel boleh punya kamar 101. Petugas tahu kamar 101 yang mana, dan di mana bangunannya.

Address yang dilihat program **bukan** address asli di chip RAM.

|&emsp;&emsp; | Artinya |
|:---|:---|
| **Virtual address** | address yang dilihat program |
| **Physical address** | address asli di RAM |

Jadi dua program bisa sama-sama memakai `0x1000`, dan isinya tetap berbeda.

## Siapa yang menerjemahkan?

Memori dibagi menjadi blok bernama **page**, umumnya **4 KB**. Setiap program punya daftar terjemahan, namanya **page table**:

| Program&emsp;&emsp; | Virtual page&emsp;&emsp; | Ada di physical page |
|:---|:---|:---|
| Game | 1 | 50 |
| Game | 2 | 12 |
| Musik | 1 | 73 |

Yang membuat daftarnya sistem operasi. Yang menerjemahkan setiap kali dipakai adalah bagian CPU bernama **MMU**.

```csharp
Console.WriteLine(Environment.SystemPageSize);     // 4096 di kebanyakan komputer
```

## Kenapa repot-repot?

1. **Aman:** program tidak bisa menyentuh memori program lain.
2. **Mudah:** setiap program merasa punya memori sendiri yang rapi.
3. **Fleksibel:** page yang berurutan boleh tersebar di RAM.

## Jadi `0x100` di catatan kita?

Itu virtual address, dan angkanya hanya contoh.

## Yang perlu diingat

- Program hanya melihat virtual address.
- Page table menerjemahkannya ke physical address.

## Definisi (untuk interview)

- **Virtual memory** adalah teknik manajemen memori yang memberi setiap process ruang address sendiri, lalu memetakannya ke memori fisik.
  - *English:* **Virtual memory** is a memory management technique that gives each process its own address space and maps it to physical memory.
- **Page** adalah blok virtual memory berukuran tetap, umumnya 4 KB. **Page table** adalah tabel yang memetakan page ke lokasi fisiknya.
  - *English:* A **page** is a fixed-size block of virtual memory, typically 4 KB. A **page table** maps pages to their physical locations.
- **MMU** (*Memory Management Unit*) adalah hardware yang melakukan penerjemahan itu.
  - *English:* The **MMU** (Memory Management Unit) is the hardware that performs this translation.

---

[Sebelumnya](04-alignment.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](06-page-fault-dan-pagefile.md)
