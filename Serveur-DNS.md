# Solution basée sur un serveur Bind9  

## 0.Création du container Docker

`sudo docker run --name bind -v /wt/bind9/config/:/etc/bind/ –p 53:53 --ti ubuntu`

##1.Préparation
###Mise à jour du système et des paquets installés

`apt-get update && apt-get upgrade`

###Installation de l'éditeur de texte "nano"

`apt-get install nano`

##2.Installation de Bind9

`apt-get install Bind9`

##3.Configuration de Bind9

###Création du fichier de zone
`sudo nano /etc/bind/db.wt9.ephec-ti.be`

`$TTL    10800  
$ORIGIN wt9.ephec-ti.be.  

@       IN      SOA     bind.wt9.ephec-ti.be. admin.wt9.ephec-ti.be. (  
                          1  
                          10800  
                          3600  
                          604800  
                          3600 )  


@                      IN      NS      bind.wt9.ephec-ti.be.  


bind                    IN      A       51.255.40.147  
intranet                IN      A       51.255.42.247  
b2b                     IN      A       51.255.40.147  
www                     IN      A       51.255.40.147  
@                       IN      A       51.255.40.147  
smtp                    IN      A       51.255.40.147  
wt9.ephec-ti.be.        IN      MX      10              smtp  
sharecloud              IN      A       51.255.40.176  
_sip._udp               SRV     0       5060            wt9.ephec-ti.be.`

###Ajout de la zone 

`sudo nano /etc/bind.named.conf.local`

`zone "wt9.ephec-ti.be." {  
       type master;  
       file "/etc/bind/db.wt9.ephec-ti.be";  
};  
`




