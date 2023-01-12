Sudo apt-get update
sudo apt-get upgrade
cd /var/www/html/
git clone // Paste the Link Of DVWA from Github
chmod -R 777 DVWA
cd DVWA/config/
ls
cp config.inc.php.dist config.inc.php // we had just made a duplicate copy
ls

nano config.inc.php
admin and Pass // Change username and Password According To You
ctrl+O // for Save
Press Enter
ctrl+x // For Exit
cd\

service mysql start
sudo mysql -u root -p
press Enter // No Password

MeriaDB > create database dvwa;
        > create user 'admin'@'127.0.0.1' identified by 'pass';
        > grant all privileges on dvwa.* to 'admin'@'127.0.0.1';
        > exit

service apache2 start

nano /etc/php/8.1/apache2/php.ini
ctrl+w // To search fopen
allow_url_include = On
ctrl+o
press enter
Ctrl+x

service apache2 reload
exit

Open Firefox
127.0.0.1/DVWA/


After Restarting Your Laptop How You Will Again Open Your DVWA
so Open Terminal 

service apache2 start
service mysql start

Open Firefox
127.0.0.1/DVWA/