# MODUL PRAKTIKUM 09
## Konstruksi Binary Tree Kustom & Algoritma Traversal (DFS & BFS)

### A. Identitas Mahasiswa

- Nama: Tasya Kenigora
- NIM: 250403010027
- Kelas:A
- Mata Kuliah: Struktur Data
- Dosen Pengampu: Abdul Aziz, M.Kom

---

### B. Deskripsi Praktikum

Praktikum ini membahas implementasi struktur data Binary Tree menggunakan bahasa pemrograman Python. Program dibuat dari awal (from scratch) dengan mengimplementasikan kelas TreeNode dan BinaryTree.

Materi yang dikerjakan meliputi perhitungan properti struktural pohon, algoritma traversal DFS (Pre-Order, In-Order, dan Post-Order), algoritma BFS (Level-Order), perhitungan ukuran direktori, rekonstruksi Binary Tree, serta pengujian otomatis menggunakan unittest.

### C. Struktur Folder

```text
pertemuan-09/
│
├── README.md
├── custom_queue.py
├── praktikum_09.py
└── test_praktikum_09.py
```

### D. Hasil Praktikum

#### 1. Konstruksi Binary Tree

Pohon yang dibuat memiliki struktur:

```text
          A
        /   \
       B     C
      / \     \
     D   E     F
```

Hasil perhitungan:

| Properti | Hasil |
|---|---:|
| Tinggi Pohon | 2 |
| Jumlah Node | 6 |
| Jumlah Daun | 3 |

#### 2. DFS Traversal

Hasil penelusuran DFS:

- Pre-Order: A, B, D, E, C, F
- In-Order: D, B, E, A, C, F
- Post-Order: D, E, B, F, C, A

#### 3. BFS Traversal

Hasil penelusuran BFS (Level-Order):

A, B, C, D, E, F

Implementasi BFS menggunakan LinkedQueue kustom untuk mengelola antrean simpul.

#### 4. Studi Kasus Ukuran Direktori

Struktur direktori terdiri dari:

- Folder Root: 0 KB
- Dokumen: 0 KB
  - Skripsi.pdf: 2400 KB
  - Laporan.docx: 600 KB
- Media: 0 KB
  - Video_Demo.mp4: 15000 KB

Hasil perhitungan total ukuran direktori:

**2400 + 600 + 15000 = 18000 KB**

#### 5. Rekonstruksi Binary Tree

Input Pre-Order:

A, B, D, E, C, F

Input In-Order:

D, B, E, A, C, F

Hasil Post-Order:

D, E, B, F, C, A

Hasil tersebut menunjukkan bahwa proses rekonstruksi Binary Tree berhasil.

---

### E. Jawaban Pertanyaan Analisis

#### Analisis 1

Berdasarkan struktur pohon yang dibuat

## H. Dokumentasi Screenshot

### 1. Hasil Program

![Hasil Program](screenshots/hasil_program.png)

### 2. Hasil Unit Testing

![Hasil Unit Testing](screenshots/hasil_unittest.png)