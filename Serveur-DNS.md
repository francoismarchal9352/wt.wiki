Solution basée sur un serveur Bind9  

0.Création du container Docker

sudo docker run --name bind -v <chemin>  –p 53:53 --ti ubuntu

1.Préparation
Mise à jour du système et des paquets installés

apt-get update && apt-get upgrade

Installation de l'éditeur de texte "nano"

apt-get install nano

2.Installation de Bind9

apt-get install Bind9

3.Configuration de Bind9

Création du fichier de zone

Ajout de la zone et du reverse

sudo nano /etc/bind/named.conf.local

Script : 
zone "wt9.ephec-ti.be." {
       type master;
       file "/etc/bind/db.wt9.ephec-ti.be";
};

Création du fichier pour le reverse

sudo nano /etc/bind/rev.wt9.ephec-ti.be
