#Solution basée sur deux serveur Apache2
#Premier container
##0.Création du container
`sudo docker run --name httpd_www -v /wt/httpd_www/config/:/etc/apache2/ -v /wt/httpd_www/config/:/var/www/  -p 80 :80 --ti  ubuntu`  
##1.Préparation
###Mise à jour du système et des paquets installés

`apt-get update && apt-get upgrade`
###Installation de l'éditeur de texte "nano"

`apt-get install nano`

##2.Installation d'Apache2
`sudo apt-get install apache2`

##3.Configuration d'Apache2
###Création des répertoires qui serviront de structures à nos sites web
`sudo mkdir –p  /var/www/www.wt9.ephec-ti.be/public_html`  
`sudo mkdir –p  /var/www/b2b.wt9.ephec-ti.be/public_html`

###Création de la page des sites
`nano /var/www/www.wt9.ephec-ti.be/public_html/index.html`  
`nano /var/www/b2b.wt9.ephec-ti.be/public_html/index.html`  
 
Editez index.html afin d'y mettre le code de votre page ensuite sauvegardez et fermez l'éditeur de texte

###Création des fichiers de virtual hosting
`sudo nano /etc/apache2/sites-available/www.wt9.ephec-ti.be.conf`  
  
Script:  
  `ServerName www.wt9.ephec-ti.be

        ServerAdmin admin@wt9.ephec-ti.be
        DocumentRoot /var/www/www.wt9.ephec-ti.be/public_html


        ErrorLog ${APACHE_LOG_DIR}/error.log
        CustomLog ${APACHE_LOG_DIR}/access.log combined

`

`sudo nano /etc/apache2/sites-available/b2b.wt9.ephec-ti.be.conf`  

Script:  
` ServerName b2b.wt9.ephec-ti.be

        ServerAdmin admin@wt9.ephec-ti.be
        DocumentRoot /var/www/b2b.wt9.ephec-ti.be/public_html


        ErrorLog ${APACHE_LOG_DIR}/error.log
        CustomLog ${APACHE_LOG_DIR}/access.log combined`

###Activation du virtual hosting
`sudo a2ensite www.wt9.ephec-ti.be.conf`  
`sudo a2ensite b2b.wt9.ephec-ti.be.conf`

###Redémarrage du serveur
`sudo service apache2 restart`

#Deuxième container
##0.Création du container
`sudo docker run --name intranet -v /wt/intranet/config/:/etc/apache2/ -v /wt/intranet/config/:/var/www/  -p 80 :80 --ti  ubuntu` 
##1.Préparation
###Mise à jour du système et des paquets installés

`apt-get update && apt-get upgrade`
###Installation de l'éditeur de texte "nano"

`apt-get install nano`

##2.Installation d'Apache2 et de ses outils
`sudo apt-get install apache2`  
`sudo apt-get install apache2-utils`

##3.Configuration d'Apache2
###Création du répertoire qui contiendra l'intranet
`sudo mkdir –p  /var/www/intranet.wt9.ephec-ti.be/public_html`
###Création de la page du site 
`sudo nano /var/www/intranet.wt9.ephec-ti.be/public_html/index.html`  
  
Editez index.html afin d'y mettre le code de votre page ensuite sauvegardez et fermez l'éditeur de texte
###Création des fichiers de virtual hosting
`sudo nano /etc/apache2/sites-available/intranet.wt9.ephec-ti.be.conf`  
Script:  
` ServerName intranet.wt9.ephec-ti.be

        ServerAdmin admin@wt9.ephec-ti.be
        DocumentRoot /var/www/intranet.wt9.ephec-ti.be/public_html


        ErrorLog ${APACHE_LOG_DIR}/error.log
        CustomLog ${APACHE_LOG_DIR}/access.log combined

<Directory "/var/www/intranet.wt9.ephec-ti.be/public_html">
    AllowOverride All
    allow from all
    Options -Indexes
  </Directory>`




###Sécurisation de l'intranet
`nano /var/www/intranet.wt9.ephec-ti.be/public_html/.htacess`

`Order deny,allow  
Deny from all  
Allow from <ip address>  
`
###Activation du virtual hosting
`sudo a2ensite intranet.wt9.ephec-ti.be.conf` 
###Redémarrage du serveur
`sudo service apache2 restart`