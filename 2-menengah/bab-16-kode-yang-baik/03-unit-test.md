# 16.3 Unit Test

**Unit test** adalah kode yang memeriksa kode lain secara otomatis.

## Kenapa perlu?

Setiap kali kode diubah, bagian yang tadinya benar bisa rusak. Memeriksa semuanya dengan tangan itu lama dan mudah terlewat.

## Contoh dengan xUnit

```
dotnet new xunit -o Sekolah.Tests
```

```csharp
public class NilaiTests
{
    [Fact]
    public void Nilai_80_lulus()
    {
        // siapkan
        var s = new Siswa { Nilai = 80 };

        // jalankan
        bool hasil = s.Lulus();

        // periksa
        Assert.True(hasil);
    }

    [Theory]
    [InlineData(70, true)]
    [InlineData(69, false)]
    public void Batas_lulus(int nilai, bool harapan)
    {
        var s = new Siswa { Nilai = nilai };
        Assert.Equal(harapan, s.Lulus());
    }
}

public class Siswa
{
    public int Nilai;
    public bool Lulus() { return Nilai >= 70; }
}
```

Jalankan dengan `dotnet test`.

- `[Fact]`: satu pemeriksaan.
- `[Theory]`: pemeriksaan yang sama dengan beberapa data.

## Apa yang diuji?

- Kasus biasa.
- **Batasnya**: 69, 70. Kesalahan paling sering ada di sini.
- Kasus aneh: kosong, `null`, minus.

## Yang perlu diingat

- Kalau menemukan bug, tulis test-nya dulu, baru perbaiki.
- Test yang lulus tidak membuktikan tidak ada bug, hanya bahwa kasus yang diuji benar.

## Definisi (untuk interview)

- **Unit test** adalah pengujian otomatis untuk bagian terkecil kode secara terpisah, misalnya satu method.
  - *English:* A **unit test** is an automated test that checks the smallest part of the code in isolation, such as a single method.
- **Arrange-Act-Assert** adalah pola menyusun test: siapkan, jalankan, periksa hasilnya.
  - *English:* **Arrange-Act-Assert** is a pattern for structuring tests: set up, run, and check the result.

---

[Sebelumnya](02-kode-yang-rapi.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](04-solid.md)
