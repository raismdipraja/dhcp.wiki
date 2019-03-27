Nagios adalah sebuah sistem monitoring handal yg memungkinkan pengguna atau admin dapat mengidentifikasi dan menyelesaikan yg terjadi pada server kalian. Untuk mengetahui lebih lanjut kehandalan serta fitur-fitur yg diberikan oleh Nagios.

•Pertama kita lakukan update dengan perintah :

Sudo apt-get update

•Install nagios 3 dan plugin dengan perintah :

Sudo apt-get install nagios3 nagios plugin •	Tambahkan password di nagion dengan perintah:

Sudo htpasswd /etc/nagios3/htpasswd.users nagiosadmin

•Kemudian masukan password untuk nagios3 .