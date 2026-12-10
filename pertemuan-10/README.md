PRAKTIKUM 10

Implementasi Binary Search Tree (BST) Kustom & Simulasi Rotasi AVL

A. Identitas Mahasiswa

- Nama: Nadila Rahma Anggraini
- NIM: 250403010016
- Kelas: A
- Mata Kuliah: INF105 – Struktur Data
- Pertemuan: 10

---

B. Tujuan Praktikum

Praktikum ini bertujuan untuk memahami dan mengimplementasikan struktur data Binary Search Tree (BST) menggunakan Python tanpa bantuan pustaka struktur data eksternal.

Melalui praktikum ini, dilakukan penerapan beberapa operasi BST, seperti penyisipan data (insert), pencarian (search), penelusuran inorder, dan penghapusan simpul (delete). Selain itu, dilakukan juga percobaan untuk membandingkan Balanced BST dan Skewed BST, menghitung Balance Factor, serta menerapkan rotasi AVL untuk memperbaiki keseimbangan pohon.

C. Hasil dan Pembahasan Praktikum

1. Tugas 1 – Konstruksi Dasar Binary Search Tree

Pada tugas pertama, dibuat dua kelas utama, yaitu "BSTNode" sebagai representasi simpul dan "BinarySearchTree" sebagai struktur pohonnya.

Beberapa metode yang diterapkan adalah:

- "insert()" untuk memasukkan data ke dalam BST.
- "search()" untuk mencari keberadaan suatu nilai.
- "inorder_traversal()" untuk menampilkan data secara berurutan dari nilai terkecil hingga terbesar.

Data yang digunakan dalam pengujian:

[50, 30, 70, 20, 40, 60, 80]

Hasil Inorder Traversal:

[20, 30, 40, 50, 60, 70, 80]

Hasil pencarian:

Cari 40: True
Cari 99: False

Analisis 1:

Operasi "inorder_traversal()" pada Binary Search Tree menghasilkan urutan data dari kecil ke besar karena proses penelusurannya menggunakan urutan Left, Node, Right (L-N-R).

Pada BST, setiap nilai yang berada di subtree kiri harus lebih kecil daripada nilai simpul utama, sedangkan nilai pada subtree kanan harus lebih besar. Ketika proses traversal dilakukan dengan mengunjungi bagian kiri terlebih dahulu, kemudian simpul utama, dan terakhir bagian kanan, seluruh data akan tersusun secara ascending.

Hal ini tetap berlaku meskipun urutan data yang dimasukkan berbeda-beda, karena posisi setiap simpul sudah diatur berdasarkan aturan Binary Search Tree saat proses penyisipan.

2. Tugas 2 – Implementasi Operasi Delete (3 Kasus Batas)

Pada tugas kedua, ditambahkan metode "find_min_node()", "delete()", dan "_delete_recursive()" untuk melakukan penghapusan simpul pada BST.

Pengujian dilakukan menggunakan data awal yang sama, yaitu:

[50, 30, 70, 20, 40, 60, 80]

Terdapat tiga kasus penghapusan yang diuji.

Kasus 1 – Menghapus Leaf Node (20)

Simpul 20 merupakan leaf node karena tidak mempunyai anak kiri maupun anak kanan. Oleh karena itu, simpul tersebut dapat langsung dihapus tanpa perlu memindahkan simpul lainnya.

Hasil:

Setelah hapus 20: [30, 40, 50, 60, 70, 80]

Kasus 2 – Menghapus Simpul dengan 1 Anak (30)

Setelah nilai 20 dihapus, simpul 30 hanya memiliki satu anak, yaitu 40. Ketika simpul 30 dihapus, posisi simpul tersebut digantikan oleh anaknya agar hubungan antarsimpul tetap terjaga.

Hasil:

Setelah hapus 30: [40, 50, 60, 70, 80]

Kasus 3 – Menghapus Simpul dengan 2 Anak (50)

Simpul 50 merupakan root dan memiliki dua anak. Penghapusan dilakukan dengan mencari In-Order Successor, yaitu nilai terkecil yang berada pada subtree kanan.

Nilai In-Order Successor pada kasus ini adalah 60. Nilai tersebut digunakan untuk menggantikan simpul 50, kemudian simpul 60 yang lama dihapus dari posisi sebelumnya.

Hasil:

Setelah hapus 50: [40, 60, 70, 80]
Root baru setelah 50 dihapus: 60

Analisis 2:

In-Order Predecessor merupakan nilai terbesar yang berada pada subtree kiri dari simpul yang akan dihapus. Untuk menemukannya, penelusuran dilakukan ke subtree kiri, kemudian mencari simpul paling kanan pada bagian tersebut.

Penggunaan In-Order Predecessor maupun In-Order Successor sama-sama dapat menjaga aturan Binary Search Tree. Hal ini karena nilai predecessor merupakan nilai terbesar yang masih lebih kecil daripada simpul utama, sedangkan successor merupakan nilai terkecil yang lebih besar daripada simpul utama.

Dengan menggunakan salah satu dari kedua nilai tersebut sebagai pengganti, susunan data tetap memenuhi aturan BST sehingga struktur pohon tetap valid.

3. Tugas 3 – Eksperimen Skewed BST dan Simulasi Rotasi AVL

Pada tugas ketiga, dilakukan percobaan untuk mengetahui pengaruh urutan penyisipan data terhadap bentuk dan tinggi pohon BST.

Selain itu, ditambahkan metode "get_height()" untuk menghitung tinggi pohon dan "get_balance_factor()" untuk menghitung keseimbangan pada suatu simpul.

Rumus Balance Factor:

BF = Height(Left) - Height(Right)

a. Pengujian Balanced BST

Data yang dimasukkan:

[40, 20, 60, 10, 30, 50, 70]

Hasil pengujian:

Balanced BST -> Height: 2, BF Root: 0

Pohon memiliki tinggi 2 dengan Balance Factor root sebesar 0. Hal ini menunjukkan bahwa tinggi subtree kiri dan kanan pada root sama.

b. Pengujian Skewed BST

Data yang dimasukkan:

[10, 20, 30, 40, 50, 60, 70]

Hasil sebelum rotasi:

Skewed BST (Sebelum Rotasi) -> Height: 6, BF Root: -6

Pada percobaan ini, data dimasukkan secara berurutan dari nilai terkecil hingga terbesar. Akibatnya, setiap simpul baru terus ditempatkan pada bagian kanan sehingga pohon membentuk struktur yang condong ke kanan.

Kondisi tersebut menyebabkan tinggi pohon meningkat dan proses pencarian dapat mengalami penurunan efisiensi hingga O(N).

c. Simulasi Rotasi AVL

Untuk memperbaiki struktur pohon yang tidak seimbang, digunakan fungsi "left_rotate()" pada beberapa simpul yang diperlukan.

Gambaran struktur pohon sebelum rotasi:

10
  \
   20
     \
      30
        \
         40
           \
            50
              \
               60
                 \
                  70

Setelah dilakukan beberapa rotasi kiri, struktur pohon menjadi:

          40
        /    \
      20      60
     /  \    /  \
   10   30  50   70

Hasil setelah rotasi:

Skewed BST (Setelah Rotasi AVL) -> Height: 2, BF Root: 0, Root Baru: 40

Dari hasil tersebut, terlihat bahwa rotasi berhasil mengurangi tinggi pohon dari 6 menjadi 2. Root yang sebelumnya bernilai 10 berubah menjadi 40 dan struktur pohon menjadi lebih seimbang.

Analisis 3:

Pustaka standar modern seperti "std::map" pada C++ dan "TreeMap" pada Java menggunakan Red-Black Tree karena struktur ini mampu menjaga keseimbangan pohon dengan proses penyesuaian yang relatif lebih sederhana.

AVL Tree memang memiliki keseimbangan yang lebih ketat sehingga pencarian data dapat sedikit lebih cepat karena tinggi pohonnya cenderung lebih rendah. Namun, ketika terjadi penyisipan dan penghapusan data, AVL Tree dapat membutuhkan lebih banyak rotasi untuk mempertahankan keseimbangannya.

Sementara itu, Red-Black Tree memiliki aturan keseimbangan yang lebih fleksibel. Hal ini membuat proses penyisipan dan penghapusan tidak memerlukan terlalu banyak penyesuaian.

Oleh karena itu, Red-Black Tree dianggap lebih sesuai untuk penggunaan umum seperti penyimpanan data berbentuk key-value, karena dapat memberikan keseimbangan performa antara pencarian, penyisipan, dan penghapusan.

4. Tugas 4 – Pengujian Otomatis (Unittest)

Pada tugas terakhir, dibuat file "test_praktikum_10.py" menggunakan modul "unittest" dari Python untuk memastikan seluruh fungsi BST dan rotasi AVL berjalan sesuai dengan hasil yang diharapkan.

Pengujian mencakup beberapa bagian berikut:

1. "test_insert_and_inorder" untuk memastikan proses penyisipan dan hasil inorder traversal benar.
2. "test_search" untuk memastikan fungsi pencarian dapat menemukan data yang tersedia dan membedakan data yang tidak ditemukan.
3. "test_delete_all_cases" untuk menguji penghapusan simpul dengan 0 anak, 1 anak, dan 2 anak.
4. "test_skewed_vs_balanced_height" untuk memeriksa tinggi pohon dan Balance Factor pada Skewed BST.
5. "test_avl_rotations" untuk menguji fungsi rotasi kanan dan rotasi kiri.

Pengujian dijalankan melalui terminal menggunakan perintah:

python -m unittest test_praktikum_10.py

Hasil pengujian:

.....
----------------------------------------------------------------------
Ran 5 tests

OK

Hasil tersebut menunjukkan bahwa kelima pengujian berhasil dijalankan tanpa ditemukan kesalahan.

D. Dokumentasi Hasil Praktikum

1. Screenshot Hasil Eksekusi Program

Berikut merupakan dokumentasi hasil eksekusi file "praktikum_10.py". Screenshot memperlihatkan hasil penyisipan, pencarian, penghapusan, perhitungan tinggi pohon, Balance Factor, serta simulasi rotasi AVL.

"Hasil Eksekusi Praktikum 10" (image/praktikum10.png)

2. Screenshot Hasil Pengujian Unittest

Berikut merupakan dokumentasi hasil pengujian otomatis menggunakan file "test_praktikum_10.py". Pengujian dilakukan untuk memastikan seluruh operasi BST dan rotasi AVL berjalan sesuai dengan hasil yang diharapkan.

"Hasil Pengujian Test Praktikum 10" (image/test_praktikum10.png)

E. Kesimpulan

Berdasarkan praktikum yang telah dilakukan, Binary Search Tree dapat digunakan untuk menyimpan dan mengelola data dengan aturan nilai pada subtree kiri lebih kecil dan nilai pada subtree kanan lebih besar daripada simpul utama.

Melalui operasi insert, search, inorder traversal, dan delete, dapat dipahami bagaimana data disusun, dicari, serta dihapus tanpa merusak aturan BST.

Percobaan Balanced BST dan Skewed BST juga menunjukkan bahwa urutan penyisipan data berpengaruh terhadap tinggi pohon dan efisiensi pencarian. Pada pohon yang dibentuk dari data berurutan, struktur dapat menjadi condong ke satu arah sehingga membutuhkan proses penyeimbangan.

Dengan simulasi rotasi AVL, struktur pohon yang awalnya tidak seimbang dapat diperbaiki sehingga tinggi pohon menjadi lebih rendah. Terakhir, pengujian menggunakan unittest membantu memastikan bahwa fungsi-fungsi yang dibuat dapat berjalan sesuai dengan hasil yang diharapkan.