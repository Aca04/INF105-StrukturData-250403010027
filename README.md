# INF105-StrukturData-250403010027-TasyaKenigora
# MODUL PRAKTIKUM 09
## Konstruksi Binary Tree Kustom & Algoritma Traversal (DFS & BFS)

### A. Identitas Mahasiswa

- **Nama:** Tasya Kenigora
- **NIM:** 250403010027
- **Kelas:** A
- **Mata Kuliah:** Struktur Data
- **Dosen Pengampu:** Abdul Aziz, M.Kom

---

### B. Deskripsi Praktikum

Praktikum ini membahas implementasi struktur data Binary Tree menggunakan bahasa pemrograman Python. Program dibuat dari awal (*from scratch*) dengan mengimplementasikan kelas `TreeNode` dan `BinaryTree`.

Materi yang dikerjakan meliputi perhitungan properti struktural pohon, algoritma traversal DFS (Pre-Order, In-Order, dan Post-Order), algoritma BFS (Level-Order), perhitungan ukuran direktori, rekonstruksi Binary Tree, serta pengujian otomatis menggunakan `unittest`.

---

### C. Struktur Folder

```text
pertemuan-09/
│
├── README.md
├── custom_queue.py
├── praktikum_09.py
├── test_praktikum_09.py
└── screenshots/
    ├── hasil_program.png
    └── hasil_unittest.png
```

---

### D. Hasil Praktikum

#### 1. Konstruksi Binary Tree

Pohon yang dibuat memiliki struktur sebagai berikut:

```text
        A
       / \
      B   C
     / \   \
    D   E   F
```

Hasil perhitungan properti Binary Tree:

| Properti | Hasil |
|---|---:|
| Tinggi Pohon | 2 |
| Jumlah Node | 6 |
| Jumlah Daun | 3 |

#### 2. DFS Traversal

Hasil penelusuran menggunakan algoritma Depth-First Search (DFS):

- **Pre-Order:** A, B, D, E, C, F
- **In-Order:** D, B, E, A, C, F
- **Post-Order:** D, E, B, F, C, A

#### 3. BFS Traversal

Hasil penelusuran menggunakan algoritma Breadth-First Search (BFS) atau Level-Order:

```text
A, B, C, D, E, F
```

Implementasi BFS menggunakan LinkedQueue kustom untuk mengelola antrean simpul.

#### 4. Studi Kasus Ukuran Direktori

Struktur direktori yang digunakan terdiri dari:

```text
Root/
├── Dokumen/
│   ├── Skripsi.pdf       (2400 KB)
│   └── Laporan.docx      (600 KB)
│
└── Media/
    └── Video_Demo.mp4    (15000 KB)
```

Hasil perhitungan total ukuran direktori:

```text
2400 + 600 + 15000 = 18000 KB
```

**Total ukuran direktori adalah 18000 KB.**

#### 5. Rekonstruksi Binary Tree

Rekonstruksi Binary Tree dilakukan menggunakan data Pre-Order dan In-Order.

**Input Pre-Order:**

```text
A, B, D, E, C, F
```

**Input In-Order:**

```text
D, B, E, A, C, F
```

**Hasil Post-Order:**

```text
D, E, B, F, C, A
```

Hasil tersebut menunjukkan bahwa proses rekonstruksi Binary Tree berhasil.

---

### E. Jawaban Pertanyaan Analisis

#### Analisis 1: Klasifikasi Binary Tree

Berdasarkan struktur pohon yang telah dibuat, yaitu A sebagai root, B dan C sebagai anak dari A, D dan E sebagai anak dari B, serta F sebagai anak kanan dari C, pohon tersebut bukan Full Binary Tree, Complete Binary Tree, Perfect Binary Tree, maupun Skewed Binary Tree.

Alasannya adalah:

1. **Bukan Full Binary Tree**, karena setiap node harus memiliki 0 atau 2 anak, sedangkan node C hanya memiliki satu anak, yaitu F.
2. **Bukan Complete Binary Tree**, karena pengisian node pada level terakhir tidak berurutan dari kiri ke kanan. Posisi anak kiri C kosong, sedangkan anak kanannya terisi F.
3. **Bukan Perfect Binary Tree**, karena setiap node internal harus memiliki dua anak. Node C hanya memiliki satu anak.
4. **Bukan Skewed Binary Tree**, karena pohon tidak membentuk satu rantai, sebab node A dan B masing-masing memiliki dua anak.

Dengan demikian, struktur tersebut termasuk **Binary Tree biasa (General Binary Tree)** dengan jumlah 6 node, 3 leaf, dan tinggi pohon 2.

#### Analisis 2: Mengapa Perhitungan Ukuran Folder Menggunakan Post-Order?

Traversal Post-Order (Left-Right-Node) digunakan karena prosesnya mengunjungi seluruh anak atau subfolder terlebih dahulu sebelum memproses folder induknya. Dengan urutan tersebut, ukuran setiap subfolder dapat dihitung terlebih dahulu, kemudian dijumlahkan ke ukuran folder induk.

Prinsip yang sama berlaku pada penghapusan direktori, yaitu file dan subfolder harus dihapus terlebih dahulu sebelum folder induknya. Jika menggunakan Pre-Order, folder induk akan diproses sebelum seluruh isinya sehingga urutannya tidak sesuai dengan kebutuhan tersebut.

#### Analisis 3: Apakah Binary Tree Dapat Dibangun Kembali Hanya dari Pre-Order dan Post-Order?

Tidak selalu. Traversal Pre-Order dan Post-Order saja tidak dapat menentukan satu struktur Binary Tree secara unik, terutama jika terdapat node yang hanya memiliki satu anak.

Contohnya, terdapat dua struktur pohon yang berbeda:

**Pohon A:**
- A sebagai root.
- B sebagai anak kiri A.

**Pohon B:**
- A sebagai root.
- B sebagai anak kanan A.

Kedua pohon tersebut memiliki hasil traversal yang sama:

- **Pre-Order:** [A, B]
- **Post-Order:** [B, A]

Meskipun hasil traversal sama, struktur kedua pohon berbeda. Oleh karena itu, diperlukan In-Order sebagai traversal tambahan agar struktur Binary Tree dapat dibangun kembali secara unik, dengan asumsi setiap nilai node berbeda.

---

### F. Dokumentasi Screenshot

#### 1. Hasil Program

![Hasil Program](screenshots/hasil_program.png)

#### 2. Hasil Unit Testing

![Hasil Unit Testing](screenshots/hasil_unittest.png)
