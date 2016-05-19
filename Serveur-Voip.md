Commande pour executer le container Docker : sudo docker run --name asterisk -t -i -p 5060:5060/udp -p 5060:5060 -v /wt/asterisk/config/:/etc/asterisk/ -v /wt/asterisk/voicemail/:/var/spool/asterisk/voicemail/ ubuntu

Paquet à installer sur le container : build-essential libxml2-dev, libncurses5-dev, linux-headers-uname -r libsqlite3-dev et libssl-dev

Telechargement d'asterisk : wgethttp://downloads.asterisk.org/pub/telephony/asterisk/releases/asterisk-10.7.0.tar.gz

installation des modules de langues et recompilation : tar xvzf asterisk-10.7.0.tar.gz cd asterik-asterisk-10.7.0 ./configure make menuselect

Dans le menu qui s'affiche, allez dans Core Sound Package et cochez à l'aide de la touche Espace CORE-SOUNDS-FR-ULAW. Quittez en pressant la touche Echap. Allez ensuite dans Music On Hold File Packages, décochez MOH-OPSOUND-WAV et cochez MOH-OPSOUND-ULAW. Enfin, allez dans Extras Sound Packages et cochez EXTRA-SOUNDS-FR-ULAW.
Revenez à l'écran principal et appuyez sur Echap pour terminer et pressez S pour sauvegarder.

Taper les commandes suivantes pour intégrer les modifications à l'installation :

make
make install
make samples
make config

démarrage d'asterisk : /etc/init.d/asterisk start
Vérification du bon fonctionnement : asterisk -cvvvvvvvvvvr

Le fichier sip.conf : pour la configuration général d’Asterisk 
Le fichier users.conf : pour la configuration des utilisateurs 
Le fichier extensions.conf : pour la configuration du Dialplan 

Ces fichiers se trouvent dans le dossier /etc/asterisk
Les fichiers de configurations utiles se trouvent dans l'onglet "code" de ce git

configurer un compte SIP à partir de n’importe quel client SIP. Sous Windows et MacOSX vous avez X-LITE Sous Android vous avez CSipSimple

Fonctionnalités : 
-> emission d'appel depuis un telephone ou un softphone SIP 
-> reception d'appel depuis un telephone ou un softphone SIP
-> Service de voicemail 
-> fonction de redirection des appels
