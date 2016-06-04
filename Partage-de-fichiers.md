# Solution basée sur le  cloud avec un serveur Owncloud (webdav)

## 1. installation d'apache2, les modules complémentaires et mariadb 

`apt-get install apache2 mariadb-server libapache2-mod-php5`<br>
`apt-get install php5-gd php5-json php5-mysql php5-curl`<br>
`apt-get install php5-intl php5-mcrypt php5-imagick`<br>

## 2. mise en place du virtualHost et du HTTPS
### Dans /etc/apache2/site-available, créer un nouveau fichier `owncloud.conf`

`# Hôte virtuel qui écoute sur le port HTTPS 443`<br>
`<VirtualHost *:443>`<br>
`DocumentRoot /var/www/`<br>
`# Activation du mode SSL`<br>
`SSLEngine On `<br>
`SSLOptions +FakeBasicAuth +ExportCertData +StrictRequire`<br>
`# On indique ou est le certificat`<br>
`SSLCertificateFile /etc/ssl/certs/owncloud.crt`<br>
`SSLCertificateKeyFile /etc/ssl/private/owncloud.key`<br>
`</VirtualHost>`<br>

### Activation du SSL
`a2enmod ssl`

### Activation du site
`a2ensite owncloud.conf`




