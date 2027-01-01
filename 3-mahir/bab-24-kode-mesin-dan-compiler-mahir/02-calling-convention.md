# 24.2 Calling Convention dan Stack Frame

> **Ibaratnya:** Aturan di loket. Formulir ditaruh di kotak kiri, hasilnya diambil di kotak kanan. Kalau semua orang mengikuti, tidak perlu bertanya lagi.

Saat method dipanggil, pemanggil dan method harus sepakat: **parameter ditaruh di mana, hasilnya di mana?** Kesepakatan ini namanya **calling convention**.

## Di Windows x64

| Yang mana&emsp;&emsp; | Tempatnya |
|:---|:---|
| parameter 1 sampai 4 (bilangan bulat, address) | `rcx`, `rdx`, `r8`, `r9` |
| parameter ke-5 dan seterusnya | stack |
| hasil | `rax` |

Linux memakai urutan register yang berbeda.

## Bukti dari .NET

```csharp
static int Lima(int a, int b, int c, int d, int e)
{
    return a + b + c + d + e;
}
```

Hasil aslinya dengan optimasi:

```
add   ecx, edx                    ; a + b
add   ecx, r8d                    ; + c
lea   eax, [rcx+r9]               ; + d
add   eax, dword ptr [rsp+0x28]   ; + e, diambil dari stack
ret
```

Empat parameter pertama ada di register. Hanya `e` yang diambil dari stack.

Di catatan dasar kita menggambar parameter di stack. Itu gambaran yang memudahkan. Kenyataannya, sebagian besar lewat register karena lebih cepat.

## Stack frame

Bagian stack milik satu panggilan method namanya **stack frame**. Isinya bisa berupa return address, register yang disimpan sementara, dan variable lokal.

Di x64, stack bertambah ke arah address yang **lebih kecil**. Jadi membuat tempat berarti **mengurangi** `rsp`:

```
sub   rsp, 48      ; siapkan 48 byte
...
add   rsp, 48      ; kembalikan
ret
```

Daftar frame yang masih aktif itulah yang kamu lihat sebagai **stack trace** saat terjadi error.

## Yang perlu diingat

- Calling convention = kesepakatan letak parameter dan hasil.
- Satu panggilan = satu stack frame.

## Definisi (untuk interview)

- **Calling convention** adalah aturan tentang cara mengirim parameter, mengembalikan nilai, dan menjaga isi register saat method dipanggil.
  - *English:* A **calling convention** is a set of rules for passing parameters, returning values, and preserving registers when a method is called.
- **Stack frame** adalah bagian stack milik satu pemanggilan method, berisi antara lain return address dan variable lokal.
  - *English:* A **stack frame** is the portion of the stack that belongs to one method call, containing items such as the return address and local variables.

---

[Sebelumnya](01-susunan-bit-perintah.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](03-optimasi-compiler.md)
