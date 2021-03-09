Linux adalah sistem operasi yang mirip dengan Unix yang setiap file dan folder mempunyai owner dan group. Sedangkan others digunakan untuk user yang tidak menjadi pemilik serta tidak di dalam group yang sama. Semua file yang ada di dalam Linux mempunyai tiga tipe user (terkadang disebut dengan kelas) di atas. Ketiga kelas itu menggambarkan perintah apa yang boleh/bisa diterapkan ke sebuah file.

Owner : Pengguna yang membuat dan memiliki file / direktori.

Group: Semua pengguna yang merupakan anggota dalam grup yang sama.

Others : Semua pengguna lainnya dalam sistem yang bukan owner atau member dari sebuah group.

1. buat 3 kelompok yang terdiri dari group menggunakan perintah **groupadd**, folder dengan perintah **mkdir**, dan user menggunakan perintah **useradd** bersamaan. lalu gabung semua user dalam satu folder dan group menggunakan perintah **usermod -a (user) -d (folder) -G (group)**

![](https://github.com/anggifha/prakerin/blob/main/c%20(1).png)

![](https://github.com/anggifha/prakerin/blob/main/c%20(2).png)

![](https://github.com/anggifha/prakerin/blob/main/c%20(3).png)

2. masuk ke folder dengan perintah cd dan buat file didalamnya menggunakan touch dan saat keluar folder menggunakan cd ..

![](https://github.com/anggifha/prakerin/blob/main/c%20(4).png)

![](https://github.com/anggifha/prakerin/blob/main/c%20(5).png)

![](https://github.com/anggifha/prakerin/blob/main/c%20(6).png)

3. terakhir, untuk melihat hasil dari group, folder, user dan file bisa menggunakan perintah cat /etc/group

![](https://github.com/anggifha/prakerin/blob/main/c%20(7).png)

maka hasilnya akan seperti ini

![](https://github.com/anggifha/prakerin/blob/main/c%20(8).png)

Perintah CHOWN dan CHMOD pada sistem operasi linux digunakan untuk mengatur hak akses dan kepemilikan file dan folder di dalam Linux. sekilas CHOWN dan CHMOD memiliki fungsi yang sama padahal tidak. 

1. **Chmod** merupakan perintah di Linux yang namanya berasal dari kata change mode (ubah mode). Perintah ini digunakan untuk mengubah mode dari file atau folder. Ada tiga jenis hak akses yang biasanya dipakai chmod beserta simbolnya, yaitu:

* r untuk read
* w untuk write
* z untuk execute

Artinya semisal kalian ingin menggunakan hak akses r,w,x maka tinggal tambahkan aja 4+2+1 = 7

umumnya, ketika menggunakan perintah chmod menggunakan angka untuk mendeklarasikan tipe hak akses yang diinginkan.

* 0 = no permission

* 1 = --x = execute

* 2 = -w- = write

* 3 = -wx = write & execute

* 4 = r-- = read

* 5 = r-x = read & execute

* 6 = rw- = read & write

* 7 = rwx = read, write, & execute

contoh penggunaan chmod dan chown sebagai berikut: 

* chmod g+w 

1. masuk ke **cd TKJ** dan masukan perintah **chmod g+w** pada direktori TKJ untuk memberikan  akses group write pada grup yang sama

![](https://github.com/anggifha/prakerin/blob/main/c%20(9).png)

2. **ls -lah** untuk melihat daftar direktori yang aktif. terlihat seperti pada gambar dibawah dimana yang sebelumnya tertulis r-- menjadi rw- pada bagian tengah. 

![](https://github.com/anggifha/prakerin/blob/main/c%20(10).png)

3. lalu beri akses kepemilikan pada file dengan perintah chown

![](https://github.com/anggifha/prakerin/blob/main/c%20(12).png)

4. melakukan pengujian pada user pada group sama apakah bisa file nya.

![](https://github.com/anggifha/prakerin/blob/main/c%20(15).png)

5. jika seperti ini maka user yang berada didalam group yang sama bisa mengakses write

![](https://github.com/anggifha/prakerin/blob/main/c%20(13).png)

* chmod g-wx 

1. masuk ke direktori yang ingin diberikan permission dan beri kepemilikan pada file

![](https://github.com/anggifha/prakerin/blob/main/c%20(19).png)

2. berikan perintah **chmod g+wx** untuk memberikan akses write dan execute pada group

![](https://github.com/anggifha/prakerin/blob/main/c%20(20).png)

3. lalu berikan perintah **chmod g-w** untuk menghilangkan akses write dan execute. disini langsung terhapus.

![](https://github.com/anggifha/prakerin/blob/main/c%20(23).png)

4. kita lakukan pengujian dengan user satu group

![](https://github.com/anggifha/prakerin/blob/main/c%20(24).png)

disini terlihat bahwa dia tidak mendapat izin untuk mengakses dan hanya bisa melihat

![](https://github.com/anggifha/prakerin/blob/main/c%20(25).png)

sedangkan user anggit tetap bisa mengakses

![](https://github.com/anggifha/prakerin/blob/main/c%20(26).png)

seperti ini

![](https://github.com/anggifha/prakerin/blob/main/c%20(27).png)

* chmod o+w

1. masuk kedalam direktori yang ingin kita berikan permission

2. berikan perintah **chmod o+w** artinya kita memberikan akses write pada other atau orang lain selain user didalam group

![](https://github.com/anggifha/prakerin/blob/main/c%20(30).png)

3. kita coba masuk dengan user dari grup lain

![](https://github.com/anggifha/prakerin/blob/main/c%20(31).png)

bisa dilihat bahwa user pada grup lain bisa mengaksesnya

![](https://github.com/anggifha/prakerin/blob/main/c%20(32).png)

4. lakukan pengujian dengan user pada grup yang sama

![](https://github.com/anggifha/prakerin/blob/main/c%20(33).png)

terlihat bahwa user pada grup yang sama tidak bisa memberikan akses write

![](https://github.com/anggifha/prakerin/blob/main/c%20(34).png)

kesimpulan: 
*setiap file dan folder memiliki akses permissionnya masing masing
*jika ingin mengurangi dan menghapus akses menggunakan (-)
*jika ingin membuat dan menambah akses menggunakan (+)
*hak akses dan kepemilikan sangat penting untuk menjaga file
