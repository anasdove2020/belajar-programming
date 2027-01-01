# 26.4 Virtual Machine dan Container

> **Ibaratnya:** Virtual machine seperti bangunan sendiri dengan pipa dan listrik sendiri. Container seperti apartemen: ruangannya terpisah, tetapi pipanya dipakai bersama.

|&emsp;&emsp; | Virtual machine&emsp;&emsp; | Container |
|:---|:---|:---|
| Kernel | punya sendiri | memakai kernel milik host |
| Ukuran | biasanya beberapa GB | bisa puluhan MB |
| Waktu menyala | puluhan detik | sering kurang dari satu detik |
| Pemisahnya | lebih kuat | lebih tipis |

**Host** adalah komputer aslinya.

## Bagaimana virtual machine bekerja?

Program bernama **hypervisor** membagi hardware untuk beberapa sistem operasi. CPU modern membantu dengan mode khusus, jadi sebagian besar perintah tetap berjalan langsung di CPU.

## Bagaimana container bekerja?

Container sebenarnya **process biasa** yang pandangannya dibatasi oleh kernel. Di Linux:

| Fitur&emsp;&emsp; | Gunanya |
|:---|:---|
| **Namespace** | membatasi apa yang terlihat: file, process, jaringan |
| **Cgroup** | membatasi pemakaian CPU dan memori |

Karena kernel-nya dipakai bersama, container Linux butuh kernel Linux. Di Windows, Docker biasanya menjalankannya di dalam virtual machine kecil.

## Pilih yang mana?

| Kebutuhan&emsp;&emsp; | Pilihan |
|:---|:---|
| memasang aplikasi dengan mudah dan cepat | container |
| sistem operasi berbeda, pemisahan lebih kuat | virtual machine |

## Yang perlu diingat

- VM meniru satu komputer. Container memisahkan process.

## Definisi (untuk interview)

- **Virtual machine** adalah komputer tiruan berbasis software yang menjalankan sistem operasinya sendiri di atas **hypervisor**.
  - *English:* A **virtual machine** is a software-based computer that runs its own operating system on top of a **hypervisor**.
- **Container** adalah process terisolasi beserta semua kebutuhannya, yang berbagi kernel dengan host. Karena itu lebih ringan daripada VM.
  - *English:* A **container** is an isolated process packaged with everything it needs, sharing the host's kernel. This makes it lighter than a VM.

---

[Sebelumnya](03-proses-boot-lebih-dalam.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](../bab-27-merancang-sistem/01-arsitektur-aplikasi.md)
