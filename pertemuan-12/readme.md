
# PRAKTIKUM 12 – BINARY HEAP DAN PRIORITY QUEUE

## Identitas Mahasiswa

- **Nama:** Nadila Rahma Anggraini
- **NIM:** 250403010016
- **Kelas:** A

## Hasil Praktikum

### 1. Hasil Eksekusi Program

Berikut merupakan hasil eksekusi program Binary Heap dan Priority Queue yang telah dibuat sesuai instruksi modul praktikum.

![Hasil Praktikum 12](images/praktikum12.png)

### 2. Hasil Pengujian Unit Test

Pengujian dilakukan menggunakan unittest untuk memastikan setiap operasi pada Binary Heap dan Priority Queue berjalan sesuai dengan hasil yang diharapkan.

![Hasil Pengujian Unit Test](images/testpraktikum12.png)

## Pertanyaan Analisis

### 1. Mengapa struktur Binary Heap sangat ideal direpresentasikan menggunakan Array 1D tanpa pointer (left/right) seperti pada Binary Search Tree?

Binary Heap merupakan Complete Binary Tree, yaitu pohon yang setiap levelnya terisi penuh, kecuali mungkin level terakhir yang diisi dari kiri ke kanan. Karena bentuknya teratur, setiap elemen dapat disimpan secara berurutan dalam array.

Hubungan antara parent dan child dapat ditentukan melalui indeks array. Untuk indeks yang dimulai dari 0, rumusnya adalah:

- Parent: `(i - 1) // 2`
- Left Child: `2 * i + 1`
- Right Child: `2 * i + 2`

Dengan representasi array, penyimpanan data menjadi lebih sederhana dan hemat memori karena tidak membutuhkan pointer untuk menghubungkan setiap node. Selain itu, posisi parent dan child dapat diketahui langsung melalui perhitungan indeks.

### 2. Diberikan Max-Heap Array: [90, 80, 70, 30, 10, 60, 50]. Tuliskan perubahan isi Array langkah demi langkah saat dilakukan operasi insert(95) lalu dilanjutkan dengan extract_max()!

**A. Operasi insert(95)**

Pertama, nilai 95 dimasukkan ke posisi terakhir array.

`[90, 80, 70, 30, 10, 60, 50, 95]`

Kemudian dilakukan proses Heapify Up dengan membandingkan nilai 95 dengan parent-nya.

1. 95 ditukar dengan 30.

   `[90, 80, 70, 95, 10, 60, 50, 30]`

2. 95 ditukar dengan 80.

   `[90, 95, 70, 80, 10, 60, 50, 30]`

3. 95 ditukar dengan 90.

   `[95, 90, 70, 80, 10, 60, 50, 30]`

Hasil akhir setelah insert(95) adalah:

`[95, 90, 70, 80, 10, 60, 50, 30]`

**B. Operasi extract_max()**

Operasi ini mengambil nilai terbesar, yaitu 95. Selanjutnya, elemen terakhir, yaitu 30, dipindahkan ke posisi root.

`[30, 90, 70, 80, 10, 60, 50]`

Kemudian dilakukan proses Heapify Down.

1. Nilai 30 dibandingkan dengan kedua anaknya, yaitu 90 dan 70. Karena 90 lebih besar, keduanya ditukar.

   `[90, 30, 70, 80, 10, 60, 50]`

2. Nilai 30 dibandingkan kembali dengan anak-anaknya, yaitu 80 dan 10. Karena 80 lebih besar, keduanya ditukar.

   `[90, 80, 70, 30, 10, 60, 50]`

Hasil akhir setelah extract_max() adalah:

`[90, 80, 70, 30, 10, 60, 50]`

Jadi, nilai yang berhasil dikeluarkan adalah **95**, sedangkan struktur Max-Heap tetap memenuhi aturan bahwa parent memiliki nilai lebih besar daripada anak-anaknya.

### 3. Mengapa kita menyertakan variabel self._counter di dalam tuple (priority, self._counter, task_name) saat memasukkan tugas ke dalam MinHeap? Apa yang terjadi jika dua tugas memiliki nilai prioritas yang sama tanpa adanya self._counter?

Variabel `self._counter` digunakan untuk menjaga urutan tugas yang memiliki prioritas sama agar tetap mengikuti urutan kedatangannya (FIFO).

Dalam MinHeap, elemen dengan prioritas terkecil akan diproses terlebih dahulu. Jika terdapat dua tugas dengan prioritas yang sama, nilai counter menjadi pembanding berikutnya. Tugas yang dimasukkan lebih awal memiliki nilai counter lebih kecil sehingga akan diproses terlebih dahulu.

Tanpa adanya counter, sistem dapat membandingkan nama tugas ketika prioritasnya sama. Akibatnya, urutan pemrosesan bisa berdasarkan urutan nama, bukan urutan tugas dimasukkan.

Dengan demikian, penggunaan `self._counter` membuat Priority Queue lebih stabil dan memastikan tugas dengan prioritas sama tetap diproses sesuai urutan kedatangannya.
