**Updating & upgrading the system:**
```bash
apt update -y
#
apt dist-upgrade -y
# -y = auto answer yes if prompted
```

**User Management:**
*Add a regular user as its not considered good habit to always login as root.*

```bash
useradd -aG sudo username
#
exit
```
**Updating the Hostname and Hosts files:**
```bash
#hostname file
/etc/hostname

#hosts file
/etc/hosts
```
**Reboot the system:**
```bash
shutdown -r now

#login as with newly created user.
```

**Install the required services:**
```bash 
#a web server & a database server
sudo apt install apache2 mariadb -y

#check installed services status with;
sudo systemctl status apache2
# 
sudo systemctl status mariadb
```

**configuring mariadb:**
```bash
sudo mariadb
```
**create a database;*
```bash
CREATE DATABASE wordpress_db DEFAULT CHARACTER SET utf8 COLLATE utf8_unicode_ci;

#show the available databases;
SHOW DATABASES;
```
**create database user and grant him privilages;*
```bash
GRANT ALL PRIVILEGES ON wordpress_db.* TO wordpress_user@localhost IDENTIFIED BY 'secret_password';

#Note: secret_password must be replaced with your prefered secret_password

#flush privilages
FLUSH PRIVILEGES;

#exit mariadb shell with;
EXIT;
```

**Download & extract wordpress zip file**
```bash
#ensure wheather that unzip & wget packages available on the system with.
command -v unzip wget
# if not install it with
sudo apt install unzip wget -y
```
**download wordpress's latest.zip file*
```bash
wget https://wordpress.org/latest.zip

#unzip the file;
unzip latest.zip
```
**change file ownership*
```bash
sudo chown -R www-data:www-data wordpress
```
**Move the directory to /var/www/*
```bash
sudo mv wordpress  /var/www/
```

**Create apache2 configuring file:**
```bash
#path to file

sudo nano /etc/apache2/sites-available/wordpress.conf
```

**Paste the configuration below & make changes accordingly;*
```bash
<VirtualHost *:80>
    DocumentRoot /var/www/wordpress
    <Directory /var/www/wordpress>
        Options FollowSymLinks
        AllowOverride Limit Options FileInfo
        DirectoryIndex index.php
        Require all granted
    </Directory>
    <Directory /var/www/wordpress/wp-content>
        Options FollowSymLinks
        Require all granted
    </Directory>
</VirtualHost>
```
**enable the wordpress.conf file with;*
```bash
sudo a2ensite wordpress.conf

#disable apache2's default webpage;
sudo dissite 000-default.conf
```

**Install additional Required packages:**
```bash
sudo apt install libapache2-mod-php php-curl php-gd php-intl php-mbstring php-mysql php-soap php-xml php-xmlrpc php-zip
```
**Load these installed apache2 modules*
```bash
sudo a2enmod rewrite
```
**Restart apache2 & mariadb servers*
```bash
sudo systemctl restart apache2 mariadb
```
**lastly check these sevices status;*
```bash
sudo systemctl status apaache2 mariadb
```

