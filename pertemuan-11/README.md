### PRAKTIKUM 11 – PEMODELAN GRAF DAN ALGORITMA TRAVERSAL

Identitas Mahasiswa

**Nama:** Nadila Rahma Anggraini  
**NIM:** 250403010016
**Kelas:** A


### A. Dokumentasi Hasil Praktikum

### 1. Hasil Eksekusi Program

![Hasil Praktikum 11](./images/hasilpraktikumm.png)

<<<<<<< Updated upstream
![Hasil Eksekusi Praktikum 11](images/hasilpraktikum.png)

2. Hasil Pengujian Unit Test

Pengujian dilakukan menggunakan "unittest" untuk memastikan setiap fungsi pada GraphMatrix dan GraphList berjalan sesuai dengan hasil yang diharapkan.

![Hasil Pengujian Unit Test](images/test.png)
=======
### 2. Hasil Pengujian Unit Test
>>>>>>> Stashed changes

![Hasil Pengujian Unit Test](./images/test.png)
B. Pertanyaan Analisis

1. Pola Simetri Adjacency Matrix pada Graf Tak Berarah

Pada graf tak berarah (undirected graph), matriks adjacency memiliki pola simetris terhadap diagonal utama. Artinya, nilai pada posisi baris ke-i dan kolom ke-j sama dengan nilai pada baris ke-j dan kolom ke-i.

Hal ini terjadi karena hubungan antar dua simpul berlaku dua arah. Jika simpul 0 terhubung dengan simpul 1, maka simpul 1 juga terhubung dengan simpul 0.

Ketika "directed=True" diaktifkan, pola simetri tersebut tidak berlaku lagi karena hubungan antar simpul memiliki arah tertentu. Jika terdapat sisi dari simpul 0 ke simpul 1, belum tentu terdapat sisi dari simpul 1 ke simpul 0. Oleh karena itu, nilai pada kedua posisi matriks dapat berbeda.

2. Mengapa visited.add(neighbor) Harus Dilakukan Saat Enqueue pada BFS?

Perintah "visited.add(neighbor)" harus dilakukan ketika simpul dimasukkan ke dalam queue agar simpul tersebut langsung ditandai sebagai sudah ditemukan.

Jika penandaan baru dilakukan ketika simpul dikeluarkan dari queue (dequeue), simpul yang sama masih bisa dimasukkan berkali-kali oleh tetangga lainnya sebelum sempat diproses.

Hal ini menyebabkan antrean berisi simpul duplikat dan membuat proses penelusuran menjadi tidak efisien. Dengan menandai simpul saat enqueue, setiap simpul cukup dimasukkan satu kali sehingga proses BFS lebih teratur dan terhindar dari penelusuran berulang.

3. Mengapa BFS Menjamin Jalur Terpendek, Sedangkan DFS Tidak?

BFS menjamin ditemukannya jalur terpendek berdasarkan jumlah sisi karena penelusurannya dilakukan secara bertahap berdasarkan tingkat jarak dari simpul awal.

BFS akan memeriksa seluruh simpul yang berjarak satu sisi terlebih dahulu, kemudian dilanjutkan ke jarak dua sisi, dan seterusnya. Dengan cara ini, jalur pertama yang ditemukan menuju tujuan merupakan jalur dengan jumlah sisi paling sedikit.

Berbeda dengan BFS, DFS menelusuri satu cabang sedalam mungkin sebelum mencoba cabang lainnya. Akibatnya, DFS bisa menemukan jalur yang lebih panjang terlebih dahulu meskipun sebenarnya terdapat jalur lain dengan jumlah sisi yang lebih sedikit.

Jadi, BFS lebih tepat digunakan untuk mencari jalur terpendek pada graf tanpa bobot, sedangkan DFS lebih berfokus pada penelusuran kedalaman graf.

C. Kesimpulan

Melalui praktikum ini, saya memahami bahwa graf dapat direpresentasikan menggunakan Adjacency Matrix maupun Adjacency List sesuai kebutuhan. Selain itu, BFS dan DFS memiliki cara penelusuran yang berbeda. BFS menggunakan antrean untuk menelusuri simpul berdasarkan tingkat jarak, sedangkan DFS menelusuri cabang secara mendalam. Penggunaan "visited" juga penting untuk mencegah simpul dikunjungi berulang kali selama proses traversal.
