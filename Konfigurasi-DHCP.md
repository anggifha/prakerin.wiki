**DHCP**
DHCP server adalah perangkat yang memudahkan penyebaran IP Address ke sebuah jaringan secara merata tanpa perlu dilakukan dengan manual atau menyebar IP Address satu persatu ke perangkat. 

siapkan hal-hal yang dibutuhkan:
1. Virtual Box
2. Debian 9.5
3. Client nya Windows 2012 r2

langsung saja ke konfigurasinya:

1. sebelumnya jaringan debiannya di setting ke bridge dan host-only
2. login su 

![](https://github.com/anggifha/prakerin/blob/main/1.png)

3. lalu masuk ke perintah **nano /etc/apt/sources.list** untuk memasukan repository

![](https://github.com/anggifha/prakerin/blob/main/2.png)

4. jika sudah ketik **apt-get update** 

![](https://github.com/anggifha/prakerin/blob/main/3.png)

5. selanjutnya download paket dhcp menggunakan **apt-get install isc-dhcp-server**

![](https://github.com/anggifha/prakerin/blob/main/8.png)

6. lalu ketikan perintah nano /etc/network/interfaces dan ubah address, gateway, dan name server sesuai koneksi yang terkoneksi dalam jaringan. tetapi pada bagian address ubah angka paling belakangnya.

![](https://github.com/anggifha/prakerin/blob/main/9.png)

![](https://github.com/anggifha/prakerin/blob/main/Screenshot_1.png)

7. lalu lakukan perintah **/etc/init.d/networking restart**

![](https://github.com/anggifha/prakerin/blob/main/11.png)

8. masuk ke **nano /etc/hosts** dan ubah IP ubah namanya

![](https://github.com/anggifha/prakerin/blob/main/12.png)

![](https://github.com/anggifha/prakerin/blob/main/26.png)

9. masuk ke **nano /etc/resolv.conf**

![](https://github.com/anggifha/prakerin/blob/main/14.png)

![](https://github.com/anggifha/prakerin/blob/main/40.png)

10. masuk ke **nano /etc/dhcp/dhcpd.conf** dan hapus pagar pada tanda yang dimerahkan dan hilangkan pagar untuk mengaktifkannya

![](https://github.com/anggifha/prakerin/blob/main/15.png)

![](https://github.com/anggifha/prakerin/blob/main/Screenshot_2.png)

dan ubah ip nya

![](https://github.com/anggifha/prakerin/blob/main/17.png)

11. lalu masuk ke **nano /etc/default/isc-dhcp-server** dan hapus pagar pada interfacesv4 lau masukan enp0s8.

![](https://github.com/anggifha/prakerin/blob/main/18.png)

![](https://github.com/anggifha/prakerin/blob/main/Screenshot_3.png)

12. masuk ke **nano /etc/sysctl.conf** dan hapus pagar

![](https://github.com/anggifha/prakerin/blob/main/20.png)

![](https://github.com/anggifha/prakerin/blob/main/21.png)

ubah router jadi 1

![](https://github.com/anggifha/prakerin/blob/main/22.png)

13. restart ulang dengan menggunakan perintah **/etc/init.d/isc-dhcp-server restart**

![](https://github.com/anggifha/prakerin/blob/main/23.png)

14.  lakukan perintah **systemctl status isc-dhcp-server** maka jika berhasil hasilnya akan terlihat active berwarna hijau.

![](https://github.com/anggifha/prakerin/blob/main/24.png)

15. lakukan pengujian pada client. jika sudah seperti ini maka sudah berhasil.

![](https://github.com/anggifha/prakerin/blob/main/Screenshot_4.png)
