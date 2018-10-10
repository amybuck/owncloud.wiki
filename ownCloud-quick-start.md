This quick start explains how to install an ownCloud server and connect to the server as a client. The following information assumes you are using Red Hat Enterprise Linux 6 and 7, with a MySQL database attached to the server network.

## Manual installation on Linux
Installing ownCloud on Linux from our Open Build Service packages is the preferred method (see [Linux Package Manager Installation](https://doc.owncloud.org/server/latest/admin_manual/installation/linux_installation.html)). These are maintained by ownCloud engineers, and you can use your package manager to keep your ownCloud server up-to-date.

## Install the required packages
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

# Install the required packages
sudo yum install httpd mariadb-server php72 php72-php \
  php72-php-gd php72-php-mbstring php72-php-mysqlnd
```
## Install ownCloud Server

**1**. Download the tar bin from [ownCloud Download Page](https://owncloud.org/install).

**2**. Download the corresponding checksum file.

**3**. Verify the MD5 or SHA256 sum.
```
md5sum -c owncloud-x.y.z.tar.bz2.md5 < owncloud-x.y.z.tar.bz2
sha256sum -c owncloud-x.y.z.tar.bz2.sha256 < owncloud-x.y.z.tar.bz2
md5sum  -c owncloud-x.y.z.zip.md5 < owncloud-x.y.z.zip
sha256sum  -c owncloud-x.y.z.zip.sha256 < owncloud-x.y.z.zip
```
**4**. Optionally verify the PGP signature.
```
wget https://download.owncloud.org/community/owncloud-x.y.z.tar.bz2.asc
wget https://owncloud.org/owncloud.asc
gpg --import owncloud.asc
gpg --verify owncloud-x.y.z.tar.bz2.asc owncloud-x.y.z.tar.bz2
```
**5**. Extract the archive contents, then run the unpacking command for your archive type.
```
tar -xjf owncloud-x.y.z.tar.bz2
unzip owncloud-x.y.z.zip
```
## Configure Apache Web Server
**1**. Create a `/etc/apache2/sites-available/owncloud.conf` file with the following lines, replacing the directory and other file paths with your own.
```
Alias /owncloud "/var/www/owncloud/"

<Directory /var/www/owncloud/>
  Options +FollowSymlinks
  AllowOverride All

 <IfModule mod_dav.c>
  Dav off
 </IfModule>

 SetEnv HOME /var/www/owncloud
 SetEnv HTTP_HOME /var/www/owncloud

</Directory>
```

**2**. Create a symlink to `/etc/apache2/sites-enabled`.
```
ln -s /etc/apache2/sites-available/owncloud.conf /etc/apache2/sites-enabled/owncloud.conf
```

**3**. Enable `mod_rewrite`.
```
a2enmod rewrite
```

**4**. Enable additional recommended modules.
```
a2enmod headers
a2enmod env
a2enmod dir
a2enmod mime
```

**5**. Disable any server-configured authentication for ownCloud, as it uses Basic authentication internally for DAV services.
```
Satisfy Any
```

**6**. When using SSL, take special note of the `ServerName`. You should specify one in the server configuration as well as in the `CommonName` field of the certificate.

**7**. Restart Apache.
```
service apache2 restart
```

## Enable SSL
Open a terminal and run these commands to enable the `ssl` module and default site.
```
a2enmod ssl
a2ensite default-ssl
service apache2 reload
```

## Run the Installation Wizard
After restarting Apache, you must complete the installation by running either the Graphical Installation Wizard or the command line with the `occ` command. To enable this, temporarily change the ownership on your ownCloud directories to your HTTP user.
```
chown -R www-data:www-data /var/www/owncloud/
```
