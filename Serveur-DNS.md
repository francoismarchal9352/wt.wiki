Voici le fichier de zone du serveur DNS:
Toutes les serveurs étant virtualisées sur la même machine physique
; ; BIND data file for group 9 2TL2 Florian Massart and François Marchal ; $TTL 3h $ORIGIN wt9.ephec-ti.be.
@ IN SOA bind.wt9.ephec-ti.be. admin.wt9.ephec-ti.be. ( 1 ; Serial 3h ; Refresh after 3 hours 1h ; Retry after 1 hour 1w ; Expire after 1 week 1h ) ; Negative caching TTL of 1 day ;
@ IN NS bind.wt9.ephec-ti.be.
bind IN A 51.255.40.147 intranet IN A 51.255.40.147 b2b IN A 51.255.40.147 www IN A 51.255.40.147
