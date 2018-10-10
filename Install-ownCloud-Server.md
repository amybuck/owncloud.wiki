This information explains how to install an ownCloud Server.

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