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

### Création du certificat auto-signé
* Création d'un dossier pour les certificats : `cd /etc/apache2/ && mkdir CertOwncloud && cd CertOwncloud`
* Génération de la clé : `openssl genrsa -out owncloud.key 1024`
* Création des  .key  et  .csr  : `openssl req -new -key owncloud.key -out owncloud.csr`
* Création du fichier de certificat : `openssl x509 -req -days 365 -in owncloud.csr -signkey owncloud.key -out owncloud.crt`
* Copie de nos certificats à l'endroit où sont stockés les autres certificats : `cp owncloud.crt /etc/ssl/certs` & `cp owncloud.key /etc/ssl/private`
* Redémarrer le service apache2 : `service apache2 restart`

