Program **TechMaster** dibuat untuk membantu sebuah toko elektronik dalam mengelola data barang, khususnya Laptop dan Smartphone. Sistem ini mampu menyimpan informasi produk, mengatur stok, serta menghitung total harga pembelian beserta pajaknya.

Dalam pembuatannya, program ini menerapkan konsep **Object-Oriented Programming (OOP)** agar struktur kode lebih rapi, aman, dan mudah dikembangkan jika suatu saat toko ingin menambah jenis barang baru.

### Tujuan

Beberapa tujuan dari pembuatan program ini antara lain:

* Membuat sistem pengelolaan stok yang lebih terstruktur
* Melindungi data penting seperti harga dan stok
* Mengurangi kesalahan saat proses transaksi
* Mempermudah perhitungan total belanja

## Analisis Penerapan Konsep OOP

### 1. Abstraction

Program menggunakan abstract class bernama **BarangElektronik** sebagai kerangka utama. Class ini tidak bisa dibuat objek secara langsung, tetapi menjadi dasar bagi class turunan seperti Laptop dan Smartphone.

Di dalamnya terdapat method `tampilkan_detail()` dan `hitung_harga_total()` yang wajib dimiliki setiap turunan. Dengan cara ini, semua jenis barang memiliki fungsi dasar yang sama meskipun isi method-nya berbeda.

Penggunaan abstraction membantu menjaga konsistensi struktur program.


### 2. Encapsulation

Data penting seperti stok dan harga dasar dibuat dalam bentuk **private attribute** sehingga tidak bisa diakses langsung dari luar class.

Untuk mengontrolnya, program menyediakan:

* Getter → untuk melihat stok
* Method `tambah_stok()` → untuk menambahkan stok dengan validasi

Jika ada input stok negatif, sistem akan menolak dan menampilkan peringatan. Hal ini bertujuan untuk mencegah kesalahan data.


### 3. Inheritance

Class Laptop dan Smartphone merupakan turunan dari BarangElektronik. Dengan pewarisan ini, kedua class tidak perlu menulis ulang atribut dasar yang sama.

Masing-masing class memiliki ciri khusus:

* **Laptop** memiliki atribut processor dan pajak sebesar 10%.
* **Smartphone** memiliki atribut kamera dengan pajak 5%.

Konsep inheritance membuat kode lebih singkat dan mudah dipahami.


### 4. Polymorphism

Walaupun memiliki nama method yang sama, setiap class menjalankan proses yang berbeda, terutama dalam perhitungan pajak.

Program juga menggunakan fungsi `proses_transaksi()` yang dapat menerima berbagai objek dalam satu list. Fungsi ini tetap bisa menjalankan method yang sesuai tanpa perlu mengecek tipe objek satu per satu.

Pendekatan ini membuat program lebih fleksibel.


## Alur Program

Secara sederhana, program berjalan dengan langkah berikut:

1. Admin membuat data produk.
2. Admin menambahkan stok (sistem akan menolak jika jumlah tidak valid).
3. User melakukan pembelian beberapa barang.
4. Program menampilkan detail pembelian.
5. Sistem menghitung total harga termasuk pajak.


## Kesimpulan

Berdasarkan hasil pembuatan program, penerapan empat pilar OOP membantu menghasilkan sistem yang lebih terorganisir dan aman. Selain itu, struktur program menjadi lebih mudah dikembangkan tanpa harus mengubah banyak bagian kode.

Program TechMaster sudah mampu menjalankan fungsi dasar manajemen inventaris serta proses transaksi sesuai kebutuhan skenario.

![alt text](image.png)
