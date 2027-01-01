# 16.5 Dependency Injection

**Dependency** adalah object lain yang dibutuhkan sebuah class. **Dependency injection** artinya object itu **diberikan dari luar**, bukan dibuat sendiri.

## Tanpa injection

```csharp
class Pesanan
{
    private Email _email = new Email();     // terikat pada Email
}
```

Mau mengganti menjadi SMS? Class ini harus dibongkar. Mau menguji? Email sungguhan ikut terkirim.

## Dengan injection

```csharp
var p = new Pesanan(new Sms());
p.Selesai();                               // SMS: Pesanan selesai

interface IPengirim { void Kirim(string pesan); }

class Email : IPengirim
{
    public void Kirim(string pesan) { Console.WriteLine("Email: " + pesan); }
}

class Sms : IPengirim
{
    public void Kirim(string pesan) { Console.WriteLine("SMS: " + pesan); }
}

class Pesanan
{
    private readonly IPengirim _pengirim;

    public Pesanan(IPengirim pengirim)
    {
        _pengirim = pengirim;
    }

    public void Selesai()
    {
        _pengirim.Kirim("Pesanan selesai");
    }
}
```

`Pesanan` hanya tahu "ada sesuatu yang bisa mengirim". Saat diuji, berikan pengirim palsu.

## Di ASP.NET

Object-nya dibuatkan otomatis:

```csharp
builder.Services.AddScoped<IPengirim, Email>();
```

| Pilihan&emsp;&emsp; | Object dibuat |
|:---|:---|
| `AddSingleton` | satu untuk seluruh program |
| `AddScoped` | satu untuk setiap request |
| `AddTransient` | baru setiap kali diminta |

## Yang perlu diingat

- Intinya sederhana: berikan lewat constructor.

## Definisi (untuk interview)

- **Dependency injection** (DI) adalah teknik memberikan dependency sebuah object dari luar, bukan dibuat sendiri di dalamnya. Ini salah satu bentuk *Inversion of Control*.
  - *English:* **Dependency injection** (DI) is a technique in which an object receives its dependencies from the outside instead of creating them itself. It is a form of Inversion of Control.

---

[Sebelumnya](04-solid.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](06-design-pattern.md)
