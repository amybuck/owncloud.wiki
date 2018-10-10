## Manual installation on Linux
Installing ownCloud on Linux from our Open Build Service packages is the preferred method (see [Linux Package Manager Installation](https://doc.owncloud.org/server/latest/admin_manual/installation/linux_installation.html)). These are maintained by ownCloud engineers, and you can use your package manager to keep your ownCloud server up-to-date.

## Install required packages
**1**. On a machine running a clean Ubuntu 16.04 LTS server, install the required and recommended modules for a typical ownCloud installation.
```
# If the add-apt-repository command is not available install software-properties-common
sudo add-apt-repository ppa:ondrej/php
sudo apt-get update

sudo apt-get install -y apache2 mariadb-server libapache2-mod-php7.2 \
    openssl php-imagick php7.2-common php7.2-curl php7.2-gd \
    php7.2-imap php7.2-intl php7.2-json php7.2-ldap php7.2-mbstring \
    php7.2-mysql php7.2-pgsql php-smbclient php-ssh2 \
    php7.2-sqlite3 php7.2-xml php7.2-zip
```
**2**. Use the following script to install `smbclient`.
```
#!/usr/bin/expect
spawn wget -O /tmp/go-pear.phar http://pear.php.net/go-pear.phar
expect eof

spawn php /tmp/go-pear.phar

expect "1-11, 'all' or Enter to continue:"
send "\r"
expect eof

spawn rm /tmp/go-pear.phar

pear install PEAR-1.9.5
pecl install smbclient
```
**3**. Install SSH2.
```
spawn pecl install ssh2
```
**4**. Install additional extension.
```
apt-get install -y php-apcu php-redis redis-server php7.2-ldap
```
**5**. Install RHEL 7.2.
```
# Enable the RHEL Server 7 repository
subscription-manager repos --enable rhel-server-rhscl-7-eus-rpms

# Install packages
sudo yum install httpd mariadb-server php72 php72-php \
  php72-php-gd php72-php-mbstring php72-php-mysqlnd
```