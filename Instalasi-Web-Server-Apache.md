![](https://github.com/anggifha/prakerin/blob/main/apache-web-server-1024x423.png)

Server HTTP Apache atau Server Web/WWW Apache adalah server web yang dapat dijalankan di banyak sistem operasi yang berguna untuk melayani dan memfungsikan situs web. Protokol yang digunakan untuk melayani fasilitas web/www ini menggunakan HTTP. 

Untuk menginstalasi Web Server pada Apache, hal-hal yang dibutuhkan : 
1. VirtualBox
2. Putty
3. File ISO Debian 9.5
4. Browser

Langkah-Langkah Instalasi : 

1. Buka Debian 9.5 yang sudah terinstal di VirtualBox dan login putty menggunakan username,'su', dan password nya.

![](https://github.com/anggifha/prakerin/blob/main/apache1.png)

2. ketik perintah 'nano /etc/apt/sources.list' untuk menambahkan repositori

![](https://github.com/anggifha/prakerin/blob/main/apache2.png)

dan beri tanda pagar pada paragraph yang 4 untuk menonaktifkan.

![](https://github.com/anggifha/prakerin/blob/main/apache3.png)

3. ketik perintah 'apt-get update'

![](https://github.com/anggifha/prakerin/blob/main/apache4.png)

4. masuk ke perintah 'apt-get install apache2' untuk menginstall apache dan ketik 'y'

![](https://github.com/anggifha/prakerin/blob/main/apache5.png)

5. masuk ke perintah 'apt-get install net-tools'

![](https://github.com/anggifha/prakerin/blob/main/apache6.png)

6. ketik perintah 'ifconfig' untuk melihat IP Address

![](https://github.com/anggifha/prakerin/blob/main/apache7.png)

7. masukan perintah 'cd /var/www/' untuk memindahkan direktori dan 'ls -lah' untuk melihat daftar direktori.

![](https://github.com/anggifha/prakerin/blob/main/apache8.png)

8. membuat file direktori baru sesuai nama dengan menggunakan perintah 'mkdir -p (nama folder)'

![](https://github.com/anggifha/prakerin/blob/main/apache9.png)

9. lalu masuk ke perintah 'chmod -R 755 (nama folder)' 

![](https://github.com/anggifha/prakerin/blob/main/apache10.png)

10. masuk ke perintah 'cd (nama folder)' untuk masuk ke dalam folder dan membuat file dengan perintah 'touch (nama file.txt)'

![](https://github.com/anggifha/prakerin/blob/main/apache11.png)

11. lalu buka file yang kita baru buat dengan 'nano (nama file).txt'

![](https://github.com/anggifha/prakerin/blob/main/apache12.png)

12. masukan apapun yang ingin di tulis lalu jika ingin disimpan dengan 'ctrl+x lalu y lalu enter'

![](https://github.com/anggifha/prakerin/blob/main/apache13.png)

13. lalu pindahkan direktori dengan perintah 'cd /etc/apache2' dan 'cd sites-avaliable' lalu lihat daftar file dalam folder.

![](https://github.com/anggifha/prakerin/blob/main/apache14.png)

14. Lalu copy file 000-default.conf dengan menggunakan nama yang berbeda. contohnya seperti 'cp 000-default.conf (nama folder).conf. lalu buka file yang telah di copy tadi dengan menggunakan perintah nano (nama folder).conf.

![](https://github.com/anggifha/prakerin/blob/main/apache15.png)

15. jika sudah terbuka seperti ini, pada bagian dokumen root ubah menjadi '/var/www/html/(nama folder)' simpan dengan 'ctrl + x'

![](https://github.com/anggifha/prakerin/blob/main/apache16.png)

16. lalu masuk ke perintah 'a2ensite download.conf' untuk mengaktifkan vhost yang telah dibuat

![](https://github.com/anggifha/prakerin/blob/main/apache17.png)

17. lalu reload apache2 dengan 'systemctl reload apache2'

![](https://github.com/anggifha/prakerin/blob/main/apache18.png)

18. masukan perintah 'cd /var/www/' untuk memindahkan direktori ke folder html dengan menggunakan 'mv download -t html' dan lihat daftarnya menggunakan ls -lah'

![](https://github.com/anggifha/prakerin/blob/main/apache19.png)

19. masuk ke 'cd html' dan 'ls -lah' untuk melihat direktori yang kita pindahkan sudah ada di html atau belum

![](https://github.com/anggifha/prakerin/blob/main/apache20.png)

20. reload kembali apache nya dengan 'systemctl reload apache2'

![](https://github.com/anggifha/prakerin/blob/main/apache21.png)

21. terakhir buka browser dan ketikan IP Address dan nama foldernya maka jika berhasil akan seperti ini 

![](https://github.com/anggifha/prakerin/blob/main/apache22.png)

22. lalu klik 'filetest.txt' untuk melihat isi file nya.

![](https://github.com/anggifha/prakerin/blob/main/apache23.png)


