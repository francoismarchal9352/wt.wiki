Commande pour executer le container Docker : sudo docker run --name asterisk -t -i -p 5060:5060/udp -p 5060:5060 -v /wt/asterisk/config/:/etc/asterisk/ -v /wt/asterisk/voicemail/:/var/spool/asterisk/voicemail/ ubuntu

Paquet à installer sur le container : build-essential libxml2-dev, libncurses5-dev, linux-headers-uname -r libsqlite3-dev et libssl-dev

Telechargement d'asterisk : wget http://downloads.asterisk.org/pub/telephony/asterisk/releases/asterisk-10.7.0.tar.gz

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


Plan de numérotation : 

[secretariat]
;include => parkedcalls
exten => _1XX,1,Dial(SIP/${EXTEN},20)
exten => _1XX,2,VoiceMail(${EXTEN}@secretariat)
exten => _2XX,1,Dial(SIP/${EXTEN},20)
exten => _2XX,2,VoiceMail(${EXTEN}@usine)
exten => _3XX,1,Dial(SIP/${EXTEN},20)
exten => _3XX,2,VoiceMail(${EXTEN}@compta)
exten => 300,1,Dial(SIP/301&SIP/302,20)
exten => 300,2,Hangup()
exten => _4XX,1,Dial(SIP/${EXTEN},20)
exten => _4XX,2,VoiceMail(${EXTEN}@commerce)
exten => _5XX,1,Dial(SIP/${EXTEN},20)
exten => _5XX,2,VoiceMail(${EXTEN}@direction)

;Numéro de la boite vocale
exten => 199,1,VoiceMailMain(${CALLERID(num)}@secretariat,s)



[usine]
exten => _1XX,1,Dial(SIP/${EXTEN},20)
exten => _1XX,2,VoiceMail(${EXTEN}@secretariat)
exten => _2XX,1,Dial(SIP/${EXTEN},20)
exten => _2XX,2,VoiceMail(${EXTEN}@usine)
exten => _3XX,1,Dial(SIP/${EXTEN},20)
exten => _3XX,2,VoiceMail(${EXTEN}@compta)
exten => 300,1,Dial(SIP/301&SIP/302,20)
exten => 300,2,Hangup()
exten => _4XX,1,Dial(SIP/${EXTEN},20)
exten => _4XX,2,VoiceMail(${EXTEN}@commerce)
exten => _5XX,1,Dial(SIP/100,20)
exten => _5XX,2,VoiceMail(${EXTEN}@direction)

;Numéro de la boite vocale
exten => 299,1,VoiceMailMain(${CALLERID(num)}@usine,s)

[compta]
exten => _1XX,1,Dial(SIP/${EXTEN},20)
exten => _1XX,2,VoiceMail(${EXTEN}@secretariat)
exten => _2XX,1,Dial(SIP/${EXTEN},20)
exten => _2XX,2,VoiceMail(${EXTEN}@usine)
exten => _3XX,1,Dial(SIP/${EXTEN},20)
exten => _3XX,2,VoiceMail(${EXTEN}@compta)
exten => _4XX,1,Dial(SIP/${EXTEN},20)
exten => _4XX,2,VoiceMail(${EXTEN}@commerce)

;Numéro de la boite vocale
exten => 399,1,VoiceMailMain(${CALLERID(num)}@compta,s)

[commerce]
exten => _1XX,1,Dial(SIP/${EXTEN},20)
exten => _1XX,2,VoiceMail(${EXTEN}@secretariat)
exten => _2XX,1,Dial(SIP/${EXTEN},20)
exten => _2XX,2,VoiceMail(${EXTEN}@usine)
exten => _3XX,1,Dial(SIP/${EXTEN},20)
exten => _3XX,2,VoiceMail(${EXTEN}@compta)
exten => 300,1,Dial(SIP/301&SIP/302,20)
exten => 300,2,Hangup()
exten => _4XX,1,Dial(SIP/${EXTEN},20)
exten => _4XX,2,VoiceMail(${EXTEN}@commerce)

;Numéro de la boite vocale
exten => 499,1,VoiceMailMain(${CALLERID(num)}@commerce,s)

[direction]
exten => _1XX,1,Dial(SIP/${EXTEN},20)
exten => _1XX,2,VoiceMail(${EXTEN}@secretariat)
exten => _2XX,1,Dial(SIP/${EXTEN},20)
exten => _2XX,2,VoiceMail(${EXTEN}@usine)
exten => _3XX,1,Dial(SIP/${EXTEN},20)
exten => _3XX,2,VoiceMail(${EXTEN}@compta)
exten => 300,1,Dial(SIP/301&SIP/302,20)
exten => 300,2,Hangup()
exten => _4XX,1,Dial(SIP/${EXTEN},20)
exten => _4XX,2,VoiceMail(${EXTEN}@commerce)
exten => _5XX,1,Dial(SIP/${EXTEN},20)
exten => _5XX,2,VoiceMail(${EXTEN}@direction)

;Numéro de la boite vocale
exten => 599,1,VoiceMailMain(${CALLERID(num)}@direction,s)

-- LEGENDE -- 

Les secrétaires numéros de 100 à 198 (199 => messagerie)
Les ouvriers numéros de 200 à 298 (299 => messagerie)
Les comptables numéros de 300 à 398 (399 => messagerie)
les commerciaux numéros de 400 à 498 (499 => messagerie)
La direction numéros de 500  à 598  (599 => messagerie)

-- Droits --

La secrétaire peut appeler et être appelée par tout les départements de l'entreprise
La secrétaire à la possibilité de rediriger les appels vers un numéro spécifique 
Les ouvriers peuvent appeler et être appelée par tout les départements de l'entreprise
Les comptables peuvent appeler et être appelée par tout les départements de l'entreprise
Les comptables ne peuvent pas appeler la direction
les comptables disposent d'un numéro qui fait sonner tous les téléphones du service comptable
Les commerciaux peuvent appeler et être appelée par tout les départements de l'entreprise
Les commerciaux ne peuvent pas appeler la direction
La direction peut appeler et être appelée par tout les départements de l'entreprise

tout le personnel dispose d'une messagerie personnelle



