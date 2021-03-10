SFTP (SSH File Transfer Protocol) atau Secure File Transfer Protocol Tool ini adalah sistem protokol yang terpisah dari FTP, tapi bekerja menggunakan cara yang sama. Tujuan SFTP adalah untuk mengamankan pengiriman atau pertukaran informasi antara server dengan klien.

Perbedaan SFTP dengan FTP terletak pada bagian Port dan Keamanan.
* Pada bagian port, SFTP menggunakan port 22 sedangkan FTP menggunakan port 21.
* Pada bagian keamanan, file yang terkirim melalui SFTP akan ter-enkripsi jadi lebih aman sedangkan file yang terkirim melalui FTP tidak ter-enkripsi.

Langkah-langkah Konfigurasi

1. Login debian dan login sebagai user danmasukan perintah **su**

![](https://github.com/anggifha/prakerin/blob/main/1.%20login.jpg)

2. Buatlah group baru dengan perintah **groupadd namagroup**

![](https://github.com/anggifha/prakerin/blob/main/1s.jpg)

3. Buat user baru dengan perintah **useradd namauser** dan masukan password.

![](https://github.com/anggifha/prakerin/blob/main/2s.jpg)

4. Masukan user ke dalam group yang sudah di buat menggunakan perintah **usermod -a -G namagroup nama user**

![](https://github.com/anggifha/prakerin/blob/main/3s.jpg)

5. Masukan kedalam direktori user dengan menggunakan perintah **cd /home/user**

![](https://github.com/anggifha/prakerin/blob/main/4s.jpg)

6. Buat direktori baru menggunakan perintah **mkdir namafolder** dan cek menggunakan perintah **ls -lah**

![](https://github.com/anggifha/prakerin/blob/main/5s.jpg)

7. Kemudian ubah kepemilikan owner dan group pada direktori yang telah dibuat dengan perintah **chown user.group namafolder**

![](https://github.com/anggifha/prakerin/blob/main/6s.jpg)

8. Selanjutnya pindah ke direktori **/etc/ssh** cek filename sshd_config

![](https://github.com/anggifha/prakerin/blob/main/7s.jpg)

9. Buat backup file dengan perintah **cp sshd_config sshc_config.backup** 

![](https://github.com/anggifha/prakerin/blob/main/8s.jpg)

10. Masuk ke **nano sshd_config** lalu buat konfigurasi manual seperti yang dberi kotak merah

![](https://github.com/anggifha/prakerin/blob/main/9s.jpg)

11. Restart sshd dengan perintah **systemctl restart sshd**

![](https://github.com/anggifha/prakerin/blob/main/10s.jpg)

12. Kemudian cek ssh dengan **netstat -tulpen** untuk mengecek apakah ssh sudah listen.

![](https://github.com/anggifha/prakerin/blob/main/11s.jpg)

13. Selanjunya lakukan pengujian dengan membuka WinSCP. Pilih protokol SFTP, masukan IP address pada Hostname, masukan username dan password dan login.

![](https://github.com/anggifha/prakerin/blob/main/12s.jpg)

14. Masuk kedalam direktori dan coba men-drag file ke dalam folder direktori

![](https://github.com/anggifha/prakerin/blob/main/13s.jpg)

15. lalu login dengan user pada group yang berbeda

![](https://github.com/anggifha/prakerin/blob/main/14s.jpg)

16. Jika seperti ini maka izin ditolak yang berarti user tidak terdaftar dalam group dan tidak dapat mem-transfer file. 

![](https://github.com/anggifha/prakerin/blob/main/15s.jpg)








