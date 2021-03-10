FTP (File Transfer Protocol) adalah internet service yang dirancang untuk membuat sambungan ke server internet tertentu atau komputer, sehingga user dapat mengirimkan file ke komputer (download) atau mengirimkan file ke server (upload). 

Langkah-langkah konfigurasi:
1. Masuk ke debian dan login user dan masukan perintah **su**

![](https://github.com/anggifha/prakerin/blob/main/1.%20login.jpg)

2. Install paket proFTP dengan perintah **apt-get install proftpd** masukan password baru di kotak yang dimerahi.

3. Buatlah user baru dengan perintah **adduser namauser**

![](https://github.com/anggifha/prakerin/blob/main/2f.jpg)

4. Lalu masuk ke direktori proftpd dengan perintah **cd/etc/proftpd**

![](https://github.com/anggifha/prakerin/blob/main/3f.jpg)

5. Buatlah direktori baru dengan menggunakan perintah **mkdir namafolder**

![](https://github.com/anggifha/prakerin/blob/main/4f.jpg)

6. Kemudian ubah permissionnya dengan perintah **Chmod 655 namafolder**

![](https://github.com/anggifha/prakerin/blob/main/5f.jpg)

7. Lalu buat group baru dengan perintah **addgroup namagroup**

![](https://github.com/anggifha/prakerin/blob/main/6f.jpg)

8. Restart FTP menggunakan perintah **systemctl restart proftpd**

![](https://github.com/anggifha/prakerin/blob/main/7f.jpg)

9.  Kemudian cek status FTP sudah active atau belum menggunakan **systemctl status proftpd**

![](https://github.com/anggifha/prakerin/blob/main/9f.jpg)

10. Lakukan pengujian dengan WinSPC. Login dengan memasukan IP Address pada bagian hostname. Lalu isi username dan passwordnya. 

![](https://github.com/anggifha/prakerin/blob/main/10f.jpg)

11. Kemudian setelah terbuka seperti ini kita mencoba transfer file dari file manager ke FTP Server dengan cara di-drag filenya.

![](https://github.com/anggifha/prakerin/blob/main/11f.jpg)

12. Lalu buka browser, tuliskan halaman FTP dan IP Addressnya.

![](https://github.com/anggifha/prakerin/blob/main/12f.jpg) 

13. Login kembali dengan mengisi username dan password

![](https://github.com/anggifha/prakerin/blob/main/13f.jpg)

![](https://github.com/anggifha/prakerin/blob/main/14f.jpg)

14. Tampilannya akan seperti ini dan file pada FTP server bisa di Download dan di simpan

![](https://github.com/anggifha/prakerin/blob/main/15f.jpg)

