
# LAPORAN PRAKTIKUM 10
## IMPLEMENTASI BINARY SEARCH TREE (BST) KUSTOM & SIMULASI BALANCED TREES (AVL ROTATION)

### A. Identitas Mahasiswa

- Mata Kuliah: INF105 - Struktur Data
- Nama: [Tasya Kenigora]
- NIM: [250403010027]
- Kelas: [A]
- Dosen Pengampu: Abdul Aziz, M.Kom

---

### B. Tujuan Praktikum

1. Memahami implementasi Binary Search Tree dari nol.
2. Mengimplementasikan operasi insert, search, inorder, dan delete.
3. Memahami perbedaan BST seimbang dan Skewed BST.
4. Menghitung Height dan Balance Factor.
5. Memahami mekanisme rotasi AVL.
6. Melakukan pengujian menggunakan unittest.

---

### C. Hasil Praktikum

#### 1. Pengujian BST Dasar

Data yang dimasukkan:

[50, 30, 70, 20, 40, 60, 80]

Hasil Inorder Traversal:

[20, 30, 40, 50, 60, 70, 80]

Hasil pencarian:
- Search 40 = True
- Search 99 = False

Kesimpulan:
Operasi Inorder Traversal berhasil menghasilkan data secara ascending. Operasi pencarian juga berhasil mengidentifikasi data yang tersedia dan tidak tersedia.

#### 2. Pengujian Delete BST

Penghapusan dilakukan secara bertahap.

- Hapus 20 (Leaf Node):
  [30, 40, 50, 60, 70, 80]

- Hapus 30 (Satu Anak):
  [40, 50, 60, 70, 80]

- Hapus 50 (Dua Anak):
  [40, 60, 70, 80]

Root baru = 60.

Kesimpulan:
Operasi delete berhasil menangani ketiga kasus penghapusan. Pada penghapusan simpul dengan dua anak, digunakan In-Order Successor untuk menggantikan simpul yang dihapus.

#### 3. Eksperimen Balanced BST dan Skewed BST

Balanced BST:
- Data: [40, 20, 60, 10, 30, 50, 70]
- Height = 2
- Balance Factor = 0

Skewed BST:
- Data: [10, 20, 30, 40, 50, 60, 70]
- Height = 6
- Balance Factor = -6

Kesimpulan:
Balanced BST mempunyai tinggi lebih rendah sehingga operasi pencarian lebih efisien. Skewed BST memiliki bentuk menyerupai linked list sehingga performanya dapat mengalami degradasi menjadi O(N).

#### 4. Simulasi Rotasi AVL

Kasus Left-Left (LL):

Sebelum rotasi:

        30
       /
      20
     /
    10

Setelah Right Rotation:

       20
      /  \
     10   30

Kasus Right-Right (RR):

Sebelum rotasi:

    10
      \
       20
         \
          30

Setelah Left Rotation:

       20
      /  \
     10   30

Kesimpulan:
Rotasi AVL mengubah hubungan pointer antarsimpul untuk memperbaiki keseimbangan pohon tanpa merusak aturan Binary Search Tree.

#### 5. Pengujian Otomatis

Perintah:

python -m unittest test_praktikum_10.py

Hasil:

Ran 5 tests

OK

Kesimpulan:
Seluruh pengujian otomatis berhasil dijalankan tanpa kesalahan.

---

### D. Jawaban Pertanyaan Analisis

#### Analisis 1

Inorder Traversal menghasilkan urutan ascending karena Binary Search Tree mempunyai aturan bahwa nilai pada subtree kiri lebih kecil daripada root, sedangkan nilai pada subtree kanan lebih besar daripada root.

Traversal dilakukan dengan urutan Left-Node-Right (LNR), yaitu mengunjungi subtree kiri, simpul induk, kemudian subtree kanan. Urutan tersebut menyebabkan nilai selalu dikunjungi dari yang terkecil sampai terbesar.

#### Analisis 2

In-Order Predecessor merupakan simpul dengan nilai terbesar pada subtree sebelah kiri dari simpul yang akan dihapus.

Cara menemukannya adalah dengan berpindah ke anak kiri, kemudian menelusuri anak kanan sampai ditemukan simpul paling kanan.

Penggunaan In-Order Predecessor maupun In-Order Successor tetap menjaga validitas BST karena keduanya merupakan nilai terdekat yang memenuhi aturan pengurutan. Dengan demikian, properti nilai subtree kiri lebih kecil dan subtree kanan lebih besar tetap terjaga.

#### Analisis 3

Red-Black Tree lebih banyak digunakan pada pustaka standar seperti std::map di C++ dan TreeMap di Java karena memiliki keseimbangan yang baik antara operasi pencarian, penyisipan, dan penghapusan.

AVL Tree memiliki keseimbangan lebih ketat sehingga pencarian dapat sedikit lebih cepat. Namun, AVL dapat memerlukan lebih banyak rotasi ketika terjadi perubahan data.

Red-Black Tree memiliki aturan keseimbangan yang lebih fleksibel sehingga operasi penyisipan dan penghapusan umumnya lebih efisien.

Oleh karena itu, Red-Black Tree lebih sesuai untuk penggunaan umum yang melibatkan banyak operasi penambahan, penghapusan, dan pencarian data.

---

### E. Dokumentasi Screenshot

Tambahkan screenshot hasil praktikum pada bagian berikut:

1. Screenshot hasil eksekusi praktikum_10.py.
2. Screenshot hasil pengujian unittest.
3. Screenshot struktur folder pertemuan-10 di VS Code.
4. Screenshot repository GitHub setelah proses push.

---

### F. Kesimpulan Akhir

Berdasarkan praktikum yang telah dilakukan, Binary Search Tree dapat digunakan untuk menyimpan dan mengelola data secara hierarkis dengan operasi penyisipan, pencarian, penelusuran, dan penghapusan.

Inorder Traversal menghasilkan data secara ascending, sedangkan operasi delete dapat menangani tiga kondisi simpul.

Eksperimen menunjukkan bahwa BST yang menerima data terurut dapat mengalami degradasi menjadi Skewed BST dengan kompleksitas O(N). Rotasi AVL dapat memperbaiki keseimbangan struktur pohon.

Seluruh implementasi diuji menggunakan unittest untuk memastikan setiap operasi berjalan sesuai dengan fungsinya.
