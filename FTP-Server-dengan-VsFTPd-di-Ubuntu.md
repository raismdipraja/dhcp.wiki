File Transfer Protocol (FTP) adalah standar protokol jaringan pada layer application yang digunakan untuk melakukan transfer file antara client dan server, dengan nomor port 21. Ada 3 aplikasi FTP server yang umum digunakan di Unix-like yaitu Pure-FTPd, VsFTPd, dan ProFTPd. Pada tutorial ini saya menggunakan VsFTPd (Very secure FTP daemon) di Ubuntu 16.04. •	Install vsftpd

sudo apt-get install vsftpd

•	Buka file konfigurasi vsftpd.conf

sudo nano /etc/vsftpd.conf

•	Aktifkan opsi write_enable dengan menghapus karakter # dan ubah nilainya menjadi YES. Opsi ini agar dapat melakukan penulisan file (upload/create/delete) pada server.

write_enable=YES

•	Restart service dan cek statusnya

sudo systemctl restart vsftpd

sudo systemctl status vsftpd

Jika status “active(running)” artinya ftp berhasil terinstal.