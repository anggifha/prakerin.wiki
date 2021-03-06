Domain Name Server atau DNS adalah sebuah sistem yang menghubungkan Uniform Resource Locator (URL) dengan Internet Protocol Address (IP Address). DNS adalah sistem yang meringkas pekerjaan ini. Kini, kita tinggal mengingat nama domain dan memasukkannya dalam address bar. DNS kemudian akan menerjemahkan domain tersebut ke dalam IP Address yang komputer pahami. Misalkan, kita ingin mengakses Google. Alih-alih menulis 172.217.0.142 ke dalam address bar, Anda tinggal memasukkan alamat Google.com. 

sebelum memulai langkah-langkah konfigurasi, kita siapkan terlebih dahulu hal-hal yang diperlukan. seperti:
1. server, menggunakan debian 9.5 dan sudah ada konfigurasi DHCP nya.
2. client, menggunakan windows 2012.

selanjutnya, memulai konfigurasi DNS:

1. masuk ke server debian dan login su

![](https://github.com/anggifha/prakerin/blob/main/1.png)

2. pastikan sudah memasukan repository, dengan mengeceknya menggunakan **nano /etc/apt/sources.list**

![](https://github.com/anggifha/prakerin/blob/main/2.png)

3. update menggunakan **apt-get update**

![](https://github.com/anggifha/prakerin/blob/main/3.png)

4. install paket bind9 dengan perintah **apt-get install bind9**

![](https://github.com/anggifha/prakerin/blob/main/7.png)

5. lalu masuk ke perintah **nano /etc/hosts**

![](https://github.com/anggifha/prakerin/blob/main/12.png)

lalu ubah ip nya

![](https://github.com/anggifha/prakerin/blob/main/26.png)

6. masuk ke **nano /etc/hostname** lalu ubah menjadi rara.net

![](https://github.com/anggifha/prakerin/blob/main/27.png)

7. masuk ke **cd /etc/bind** dan ls untuk melihat file yang ada. lalu ke *cp db.127 db.192** dan **cp db.local db.rara.net** untuk men-copy

![](https://github.com/anggifha/prakerin/blob/main/28.png)

8. masuk ke **nano named.conf.default-zones**

![](https://github.com/anggifha/prakerin/blob/main/30.png)

ubah seperti yang digaris bawahi

![](https://github.com/anggifha/prakerin/blob/main/31.png)

9. lalu masuk ke **nano db.192** dan ubah seperti contoh

![](https://github.com/anggifha/prakerin/blob/main/32.png)

10. lakukan seperti contoh juga pada rara.net dengan perintah **nano db.rara.net**

![](https://github.com/anggifha/prakerin/blob/main/33.png)

11. buka perintah **nano /etc/resolv.conf** ubah name servernya menjadi ip address dan dibawahnya menjadi search rara.net

![](https://github.com/anggifha/prakerin/blob/main/34.png)

12. restart networknya

![](https://github.com/anggifha/prakerin/blob/main/35.png)

13. cek apakah dnsnya sudah listen

![](https://github.com/anggifha/prakerin/blob/main/36.png)

14. lakukan pengujian dengan nslookup ip address dan domain name

![](https://github.com/anggifha/prakerin/blob/main/37.png)

![](https://github.com/anggifha/prakerin/blob/main/39.png)






