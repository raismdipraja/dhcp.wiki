Cara Konfigurasi DHCP Server di Ubuntu Server 16.04

•Aplikasi yang dibutuhkan dalam menjalankan peket DHCP Server, adalah isc-dhcp-server. Untuk perintah instalasinya sebagai berikut:

Sudo apt install Isc-dhcp-server

•Buka settingan DHCPnya, dengan perintah :

Sudo nano /etc/dhcp/dhcp.conf

•Lalu kita cari baris” A slightly different configuration for an internal subnet.” Kemudian hapus tanda “#” lalu edit dan sesuaikan dengan konfigurasi yang anda mau.

A slightly different configuration for an internal subnet.
subnet 192.168.1.0 netmask 255.255.255.0 {

range 192.168.1.20 192.168.1.30;

option domain-name-servers ubuntuserver.ostechnix.lan;

option domain-name "ostechnix.lan";

option routers 192.168.1.1;

option broadcast-address 192.168.1.255;

default-lease-time 600;

max-lease-time 7200;

} •	Restart dhcp services dengan perintah :

sudo systemctl restart isc-dhcp-server

•	Cek status dhcp dengan perintah:

sudo systemctl status isc-dhcp-server

jika status active(running) maka konfigurasi telah berhasil.