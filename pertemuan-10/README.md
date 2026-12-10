## PRAKTIKUM 10 – BINARY SEARCH TREE DAN AVL TREE

**Nama:** Nadila Rahma Anggraini  
**NIM:** 250403010016
**Kelas:** A

## A. Dokumentasi Hasil Praktikum

### 1. Hasil Eksekusi Program

![Hasil Praktikum 10](./image/praktikum10.png)

### 2. Hasil Pengujian Unit Test

![Hasil Pengujian Unit Test](./image/test_praktikum10.png)

B. Analisis

1. Mengapa inorder_traversal() selalu menghasilkan urutan ascending?

Operasi "inorder_traversal()" menghasilkan urutan dari nilai terkecil ke terbesar karena proses penelusurannya dilakukan dengan urutan Left, Root, Right.

Pada Binary Search Tree, setiap nilai pada subtree kiri lebih kecil daripada nilai root, sedangkan nilai pada subtree kanan lebih besar daripada root. Oleh karena itu, ketika traversal dilakukan dengan urutan tersebut, seluruh data akan tersusun secara ascending.

Urutan penyisipan data tidak memengaruhi hasil akhirnya karena BST tetap mempertahankan aturan tersebut setiap kali data dimasukkan.

2. Di manakah letak In-Order Predecessor dan mengapa tetap menjaga properti BST?

In-Order Predecessor merupakan nilai terbesar yang berada pada subtree kiri dari simpul yang akan dihapus. Cara menemukannya adalah dengan bergerak ke subtree kiri, kemudian terus ke kanan sampai menemukan simpul paling kanan.

Penggunaan In-Order Predecessor tetap menjaga properti BST karena nilainya lebih kecil daripada root dan lebih besar daripada nilai lain di subtree kiri. Dengan demikian, penggantian menggunakan In-Order Predecessor maupun In-Order Successor tetap mempertahankan aturan BST.

3. Mengapa std::map dan TreeMap lebih memilih Red-Black Tree dibandingkan AVL Tree?

Red-Black Tree lebih sering digunakan pada struktur penyimpanan key-value umum karena memiliki keseimbangan yang lebih fleksibel dibandingkan AVL Tree.

AVL Tree memiliki keseimbangan yang lebih ketat sehingga pencarian bisa sedikit lebih cepat. Namun, proses penyisipan dan penghapusan pada AVL Tree dapat membutuhkan lebih banyak rotasi untuk mempertahankan keseimbangannya.

Sementara itu, Red-Black Tree dapat menjaga tinggi pohon tetap logarithmic dengan proses penyesuaian yang relatif lebih sedikit. Hal ini membuatnya cocok untuk penggunaan umum yang melibatkan operasi pencarian, penyisipan, dan penghapusan secara berulang.

C. Kesimpulan

Melalui praktikum ini, dapat dipahami bahwa Binary Search Tree memiliki aturan penyimpanan data yang membuat proses pencarian dan traversal lebih terstruktur. Operasi penyisipan, pencarian, dan penghapusan dapat dilakukan dengan mempertahankan properti BST. Selain itu, penggunaan rotasi AVL membantu memperbaiki kondisi pohon yang tidak seimbang sehingga proses pencarian menjadi lebih efisien.
