This quick start explains how to install an ownCloud server and connect to the server as a client. The following information assumes you are using Red Hat Enterprise Linux 6 and 7, with a MySQL database attached to the server network.

## Installation quick steps
1. Verify you have met all installation requirements (see [System Requirements](https://doc.owncloud.org/server/latest/admin_manual/installation/system_requirements.html) and [deployment considerations](https://doc.owncloud.org/server/latest/admin_manual/installation/deployment_considerations.html)).
2. Install the required packages.
3. Download the ownCloud tar from [ownCloud Download Page](https://owncloud.org/install).
4. Verify the MD5 or SHA256 checksum file.
5. Extract the archive contents.
6. Install and configure the ownCloud server.

## Manual installation on Linux
Installing ownCloud on Linux from our Open Build Service packages is the preferred method (see [Linux Package Manager Installation](https://doc.owncloud.org/server/latest/admin_manual/installation/linux_installation.html)). These are maintained by ownCloud engineers, and you can use your package manager to keep your ownCloud server up-to-date.

## Install the required packages
**Step 1**. On a machine running a clean Ubuntu 16.04 LTS server, install the required and recommended modules for a typical ownCloud installation.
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
**Step 2**. Use the following script to install the smbclient.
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
**Step 3**. Install SSH2.
```
spawn pecl install ssh2
```





