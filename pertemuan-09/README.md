# INF105-StrukturData-250403010016

# Laporan Praktikum 09 – Struktur Data (INF105)

**Topik:** Konstruksi Binary Tree Kustom dan Algoritma Traversal (DFS & BFS)

**Nama:** Nadila Rahma Anggraini  
**NIM:** 20403010016
**Kelas:** A

---

## 1. Hasil Eksekusi Program

Pada praktikum ini, program dibuat untuk memahami cara membangun dan mengelola struktur data Binary Tree menggunakan Python. Program juga menerapkan beberapa metode traversal untuk mengunjungi setiap simpul (node) dalam pohon.

### A. Hasil Eksekusi Program

Berikut merupakan dokumentasi hasil ketika program dijalankan melalui terminal Python.

![Hasil Eksekusi Program](images/hasil-program.png.png)

### B. Hasil Pengujian Program (Unit Testing)

Pengujian dilakukan menggunakan `pytest` untuk memastikan setiap fungsi yang dibuat dapat berjalan sesuai dengan yang diharapkan. Pengujian ini mencakup fungsi pada Binary Tree dan Custom Queue.

![Hasil Unit Testing](images/hasil-testing.png.png)

---

## 2. Jawaban Pertanyaan Analisis

### 1. Termasuk kategori apakah Binary Tree yang dibangun pada Tugas 1?

Berdasarkan struktur pohon yang dibuat pada Tugas 1, yaitu A sebagai root, B dan C sebagai anak dari A, D dan E sebagai anak dari B, serta F sebagai anak kanan dari C, pohon tersebut termasuk **General Binary Tree**.

Pohon ini tidak termasuk jenis Full, Complete, Perfect, maupun Skewed Binary Tree. Alasannya sebagai berikut:

- **Bukan Full Binary Tree:** Pada Full Binary Tree, setiap simpul harus memiliki dua anak atau tidak memiliki anak sama sekali. Pada pohon yang dibuat, simpul C hanya memiliki satu anak, yaitu F.
- **Bukan Complete Binary Tree:** Pada Complete Binary Tree, setiap level harus terisi penuh, kecuali level terakhir yang pengisiannya harus dimulai dari sebelah kiri. Pada pohon ini, posisi anak kiri dari C kosong, sedangkan anak kanannya terisi.
- **Bukan Perfect Binary Tree:** Perfect Binary Tree mengharuskan semua simpul yang bukan daun memiliki dua anak dan seluruh daun berada pada level yang sama. Struktur pohon ini tidak memenuhi kedua ketentuan tersebut.
- **Bukan Skewed Binary Tree:** Skewed Binary Tree merupakan pohon yang cabangnya cenderung hanya ke satu arah, baik kiri maupun kanan. Sementara itu, pohon yang dibuat memiliki percabangan ke dua arah.

Jadi, berdasarkan bentuk dan susunan simpulnya, pohon tersebut termasuk General Binary Tree karena tidak memenuhi karakteristik khusus dari keempat jenis Binary Tree lainnya.

### 2. Mengapa penghitungan ukuran direktori dan penghapusan direktori menggunakan Post-Order Traversal?

Post-Order Traversal merupakan metode penelusuran pohon dengan urutan Left, Right, kemudian Node (LRN). Artinya, program akan mengunjungi anak kiri terlebih dahulu, dilanjutkan anak kanan, dan terakhir simpul induknya.

Metode ini digunakan dalam penghitungan ukuran direktori dan penghapusan folder karena kedua proses tersebut perlu menyelesaikan bagian di dalam folder terlebih dahulu sebelum memproses folder utamanya.

**a. Penghitungan ukuran direktori**

Ketika menghitung ukuran sebuah folder, program harus menghitung semua file dan subfolder yang terdapat di dalamnya terlebih dahulu. Setelah itu, seluruh ukuran tersebut dijumlahkan untuk mendapatkan ukuran total folder induk.

Jika folder induk dihitung lebih dahulu, ukuran dari file dan subfolder yang ada di dalamnya belum diketahui secara lengkap. Oleh karena itu, Post-Order Traversal lebih sesuai digunakan.

**b. Penghapusan direktori**

Dalam proses penghapusan folder, isi folder harus dihapus terlebih dahulu sebelum folder utamanya dihapus. Hal ini karena folder masih memiliki file atau subfolder di dalamnya.

Dengan Post-Order Traversal, program akan menghapus bagian paling dalam terlebih dahulu, kemudian bergerak ke folder induknya. Cara ini membuat proses penghapusan berjalan lebih teratur dan menghindari masalah karena masih adanya isi folder yang belum dihapus.

Jadi, Post-Order Traversal digunakan karena prosesnya mengutamakan penyelesaian simpul anak sebelum simpul induk.

### 3. Apakah sebuah Binary Tree dapat direkonstruksi secara unik hanya dari Pre-Order dan Post-Order Traversal tanpa In-Order?

Tidak selalu. Binary Tree tidak dapat direkonstruksi secara unik hanya menggunakan Pre-Order dan Post-Order apabila terdapat simpul yang hanya memiliki satu anak.

Hal ini terjadi karena kedua metode traversal tersebut tidak memberikan informasi yang cukup untuk menentukan apakah anak tunggal tersebut berada di sebelah kiri atau sebelah kanan.

Sebagai contoh, terdapat dua struktur pohon berikut:

**Pohon pertama: Anak di sebelah kiri**

- A merupakan root.
- B merupakan anak kiri dari A.

**Pohon kedua: Anak di sebelah kanan**

- A merupakan root.
- B merupakan anak kanan dari A.

Walaupun kedua pohon memiliki struktur yang berbeda, hasil traversal-nya tetap sama, yaitu:

- **Pre-Order (NLR):** A, B
- **Post-Order (LRN):** B, A

Dari contoh tersebut, dapat diketahui bahwa dua pohon yang berbeda bisa menghasilkan urutan Pre-Order dan Post-Order yang sama.

Oleh karena itu, diperlukan In-Order Traversal sebagai informasi tambahan agar posisi simpul dapat diketahui dengan lebih jelas. Namun, untuk pohon umum yang memiliki simpul dengan satu anak, ketiga urutan traversal tersebut pun perlu dilengkapi dengan informasi struktur atau penanda tambahan agar rekonstruksinya benar-benar unik.

---

## 3. Kesimpulan

Berdasarkan praktikum yang telah dilakukan, dapat dipahami bahwa Binary Tree merupakan struktur data yang memiliki hubungan antara simpul induk dan simpul anak. Setiap simpul dapat memiliki maksimal dua anak, yaitu anak kiri dan anak kanan.

Melalui praktikum ini, saya mempelajari cara membangun Binary Tree, mengenali jenis-jenis Binary Tree, serta memahami metode traversal seperti Pre-Order, In-Order, Post-Order, dan Breadth-First Search (BFS).

Selain itu, saya juga memahami bahwa pemilihan metode traversal perlu disesuaikan dengan kebutuhan program. Contohnya, Post-Order digunakan untuk menghitung ukuran direktori dan menghapus folder karena simpul anak harus diproses terlebih dahulu sebelum simpul induknya.

Pengujian menggunakan Unit Testing juga membantu memastikan bahwa fungsi-fungsi yang dibuat dapat berjalan sesuai dengan hasil yang diharapkan.

Dengan praktikum ini, pemahaman mengenai struktur data Binary Tree dan penerapannya dalam pemrograman Python menjadi lebih baik.
