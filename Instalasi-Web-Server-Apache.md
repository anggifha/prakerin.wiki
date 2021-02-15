![](https://github.com/anggifha/prakerin/blob/main/apache-web-server-1024x423.png)

Server HTTP Apache atau Server Web/WWW Apache adalah server web yang dapat dijalankan di banyak sistem operasi yang berguna untuk melayani dan memfungsikan situs web. Protokol yang digunakan untuk melayani fasilitas web/www ini menggunakan HTTP. 

Untuk menginstalasi Web Server pada Apache, hal-hal yang dibutuhkan : 
1. VirtualBox
2. Putty
3. File ISO Debian 9.5
4. Browser

Langkah-Langkah Instalasi : 

1. Buka Debian 9.5 yang sudah terinstal di VirtualBox dan login putty menggunakan usenrname,'su', dan password nya.

![](https://github.com/anggifha/prakerin/blob/main/1.png)

2. ketik perintah 'nano /etc/apt/sources.list' untuk menambahkan repositori

dan beri tanda pagar pada paragraph yang 4 untuk menonaktifkan.

3. ketik perintah 'apt-get update'

4. masuk ke perintah 'apt-get install apache2' untuk menginstall apache dan ketik 'y'

5. masuk ke perintah 'apt-get install net-tools'

6. ketik perintah 'ifconfig' untuk melihat IP Address

7. masukan perintah 'cd /var/www/' untuk memindahkan direktori dan 'ls -lah' untuk melihat daftar direktori.

8. membuat file direktori baru sesuai nama dengan menggunakan perintah 'mkdir -p (nama folder)'

9. lalu masuk ke perintah 'chmod -R 755 (nama folder)' 

10. masuk ke perintah 'cd (nama folder)' untuk masuk ke dalam folder dan membuat file dengan perintah 'touch (nama file.txt)'

11. lalu buka file yang kita baru buat dengan 'nano (nama file).txt'

12. masukan apapun yang ingin di tulis lalu jika ingin disimpan dengan 'ctrl+x lalu y lalu enter'

13. lalu pindahkan direktori dengan perintah 'cd /etc/apache2' dan 'cd sites-avaliable' lalu lihat daftar file dalam folder.

14. Lalu copy file 000-default.conf dengan menggunakan nama yang berbeda. contohnya seperti 'cp 000-default.conf (nama folder).conf. lalu buka file yang telah di copy tadi dengan menggunakan perintah nano (nama folder).conf.

8. jika sudah terbuka seperti ini, pada bagian dokumen root ubah menjadi '/var/www/html/(nama folder)' simpan dengan 'ctrl + x'

9. lalu masuk ke perintah 'a2ensite download.conf' untuk mengaktifkan vhost yang telah dibuat

10. lalu reload apache2 dengan 'systemctl reload apache2'

11. masukan perintah 'cd /var/www/' untuk memindahkan direktori ke folder html dengan menggunakan 'mv download -t html' dan lihat daftarnya menggunakan ls -lah'

12. masuk ke 'cd html' dan 'ls -lah' untuk melihat direktori yang kita pindahkan sudah ada di html atau belum

13. reload kembali apache nya dengan 'systemctl reload apache2'

14. terakhir buka browser dan ketikan IP Address dan nama foldernya maka jika berhasil akan seperti ini 

15. lalu klik 'filetest.txt' untuk melihat isi file nya.


