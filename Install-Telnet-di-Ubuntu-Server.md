Untuk menginstal telnet gunakan perintah dibawah ini:

sudo apt-get install xinetd telnetd

•	Gunakan teks editor nano untuk mengedit dan konfigurasi telnet menggunakan perintah dibawah ini:

Sudo nano /etc/inetd.conf

•	Lalu tambahkan script dibawah ini :

telnet stream tcp nowait telnetd /usr/sbin/tcpd /usr/sbin/in.telnetd

•	Edit isi file di:

Sudo nano /etc/xinetd.conf

•	Lalu salin teks dibawah ini:

Simple configuration file for xinetd
Some defaults, and include /etc/xinetd.d/
Defaults

{

Please note that you need a log_type line to be able to use log_on_success
and log_on_failure. The default is the following :
log_type = SYSLOG daemon info
instances = 60

log_type = SYSLOG authpriv

log_on_success = HOST PID

log_on_failure = HOST

cps = 25 30

}

•	Untuk dapat merubah nomor port dapat dengan cara :

Sudo nano /etc/services

•	Lalu ubah sesuka kalian:

telnet 23/tcp

•	Konfigurasi telnet di:

Sudo nano etc/xinetd.d/telnet

•	Lalu ikuti seperti di bawah ini:

default: on
description: The telnet server serves telnet sessions; it uses
unencrypted username/password pairs for authentication.
service telnet

{

disable = no

flags = REUSE

socket_type = stream

wait = no

user = root

server = /usr/sbin/in.telnetd

log_on_failure += USERID

}

only_from = 192.168.120.0/24 #Only users in 192.168.120.0 can access to

only_from = .bob.com #allow access from bob.com

no_access = 192.168.120.{101,105} #not allow access from the two IP.

access_times = 8:00-9:00 20:00-21:00 #allow access in the two times

•	Perintah untuk restart telnet

sudo /etc/init.d/xinetd restart