# 12.3 Linked List

**Linked list** adalah data yang tidak berjejer. Setiap bagian menyimpan **address** bagian berikutnya.

```
[ 1 | addr ] ---> [ 2 | addr ] ---> [ 4 | null ]
```

Setiap kotak disebut **node**. Yang terakhir berisi `null`.

```csharp
Node c = new Node { Isi = 4 };
Node b = new Node { Isi = 2, Berikutnya = c };
Node a = new Node { Isi = 1, Berikutnya = b };

Node? n = a;
while (n != null)
{
    Console.WriteLine(n.Isi);      // 1, 2, 4
    n = n.Berikutnya;
}

class Node
{
    public int Isi;
    public Node? Berikutnya;
}
```

## Menyisipkan data

Cukup ubah address, tidak perlu menggeser apa pun:

```
sebelum : [1] --> [4]
sesudah : [1] --> [2] --> [4]
```

## Dibandingkan dengan array

|&emsp;&emsp; | Array&emsp;&emsp; | Linked list |
|:---|:---|:---|
| Ambil data ke-n | O(1) | O(n), harus ditelusuri |
| Sisip di tengah | O(n), menggeser | O(1), kalau node-nya sudah dipegang |
| Memori | berjejer, hemat | tersebar, ada tambahan address |

Dalam praktik, `List` hampir selalu lebih cepat, karena data yang berjejer lebih cocok untuk CPU. Linked list penting dipelajari karena menjadi dasar tree dan graph.

## Yang perlu diingat

- Node = data + address node berikutnya.
- C# menyediakannya sebagai `LinkedList<T>`.

## Definisi (untuk interview)

- **Linked list** adalah struktur data yang terdiri dari node, dan setiap node berisi data serta reference ke node berikutnya. Menyisipkan di node yang sudah diketahui O(1), sedangkan mencari O(n).
  - *English:* A **linked list** is a data structure made of nodes, where each node contains data and a reference to the next node. Inserting at a known node is O(1), while searching is O(n).

---

[Sebelumnya](02-list.md) | [Daftar isi](../../daftar-isi.md) | [Berikutnya](04-stack-dan-queue.md)
