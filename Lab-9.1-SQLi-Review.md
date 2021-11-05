sudo systemctl enable mysqld 
sudo systemctl restart mysqld
sudo mysql_secure_installation


Switch to unix_socket authentication [Y/n] n
Change the root password? [Y/n] Y
Remove anonymous users? [Y/n] y
Disallow root login remotely? [Y/n] y
Remove test database and access to it? [Y/n] y
Reload privilege tables now? [Y/n] y

mkdir -p ~/sec335/week9
cd ~/sec335/week9
git clone https://github.com/skyblueee/sqli-labs-php7.git
cd sqli-labs-php7

nano sql-connections/db-creds.inc

php -S 127.0.0.1:8090 -t . - this worked when i ran it within the "sqli-labs-php7" directory