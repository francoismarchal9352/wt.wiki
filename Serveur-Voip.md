# Solution basée sur un serveur asterisk

## 0. Création du container Docker
`sudo docker run --name asterisk -t -i -p 5060:5060/udp -p 5060:5060 -v /wt/asterisk/config/:/etc/asterisk/ -v /wt/asterisk/voicemail/:/var/spool/asterisk/voicemail/ ubuntu`

## 1. Préparation 
### Mise à jour du système et des paquets installés
`apt-get update && apt-get upgrade`

### Installation des paquets nécessaire à astérisk
`apt-get install build-essential libxml2-dev libncurses5-dev linux-headers- uname -r libsqlite3-dev libssl-dev`

### installation de wget
`apt-get install wget`

### Téléchargement d'astérisk depuis le site officiel
`wget http://downloads.asterisk.org/pub/telephony/asterisk/releases/asterisk-10.7.0.tar.gz`

## 2. Installation d'astérisk
### Extraction de l'archive 
`tar xvzf asterisk-10.7.0.tar.gz`<br>
`cd asterik-asterisk-10.7.0`

### Selection des modules de langues
`./configure`<br>
`make menuselect `<br>

Dans le menu qui s'affiche, 
* Allez dans `Core Sound Package` et cochez à l'aide de la touche Espace `CORE-SOUNDS-FR-ULAW`. 
* Quittez en pressant la touche `Echap`. 
* Allez ensuite dans `Music On Hold File Packages`, décochez `MOH-OPSOUND-WAV` et cochez `MOH-OPSOUND-ULAW`. 
* Allez dans `Extras Sound Packages` et cochez `EXTRA-SOUNDS-FR-ULAW`.
* Revenez à l'écran principal et appuyez sur `Echap` pour terminer et pressez `S` pour sauvegarder.

### Intégration des modifications à l'installation 
`make`<br>
`make install`<br>
`make samples`<br>
`make config`<br>

## 3. Démarrage du serveur asterisk
`/etc/init.d/asterisk start`

## 4. Vérification du bon fonctionnement 
`asterisk -cvvvvvvvvvvr`

## Fichiers de configuration 
### Ces fichiers se trouvent dans le dossier /etc/asterisk

* sip.conf : pour la configuration général d’Asterisk 
* users.conf : pour la configuration des utilisateurs 
* extensions.conf : pour la configuration du Dialplan 
* voicemail.conf : pour la configuration des boites vocales

-> Fichiers disponible dans l'onglet code  <-

## Configuration un compte SIP à partir de n’importe quel client SIP. 
### Sous Windows et MacOSX : X-LITE 
### Sous Android : CSipSimple

### Fonctionnalités : 
* Emission d'appel depuis un telephone ou un softphone SIP 
* Reception d'appel depuis un telephone ou un softphone SIP
* Appel Groupé
* Service de voicemail 

### Plan de numérotation

[secretariat]<br>
exten => _1XX,1,Dial(SIP/${EXTEN},20)<br>
exten => _1XX,2,VoiceMail(${EXTEN}@secretariat)<br>
exten => _2XX,1,Dial(SIP/${EXTEN},20)<br>
exten => _2XX,2,VoiceMail(${EXTEN}@usine)<br>
exten => _3XX,1,Dial(SIP/${EXTEN},20)<br>
exten => _3XX,2,VoiceMail(${EXTEN}@compta)<br>
exten => 300,1,Dial(SIP/301&SIP/302,20)<br>
exten => 300,2,Hangup()<br>
exten => _4XX,1,Dial(SIP/${EXTEN},20)<br>
exten => _4XX,2,VoiceMail(${EXTEN}@commerce)<br>
exten => _5XX,1,Dial(SIP/${EXTEN},20)<br>
exten => _5XX,2,VoiceMail(${EXTEN}@direction)<br>

;Numéro de la boite vocale<br>
exten => 199,1,VoiceMailMain(${CALLERID(num)}@secretariat,s)<br>



[usine]<br>
exten => _1XX,1,Dial(SIP/${EXTEN},20)<br>
exten => _1XX,2,VoiceMail(${EXTEN}@secretariat)<br>
exten => _2XX,1,Dial(SIP/${EXTEN},20)<br>
exten => _2XX,2,VoiceMail(${EXTEN}@usine)<br>
exten => _3XX,1,Dial(SIP/${EXTEN},20)<br>
exten => _3XX,2,VoiceMail(${EXTEN}@compta)<br>
exten => 300,1,Dial(SIP/301&SIP/302,20)<br>
exten => 300,2,Hangup()<br>
exten => _4XX,1,Dial(SIP/${EXTEN},20)<br>
exten => _4XX,2,VoiceMail(${EXTEN}@commerce)<br>
exten => _5XX,1,Dial(SIP/100,20)<br>
exten => _5XX,2,VoiceMail(${EXTEN}@direction)<br>

;Numéro de la boite vocale<br>
exten => 299,1,VoiceMailMain(${CALLERID(num)}@usine,s)<br>

[compta]<br>
exten => _1XX,1,Dial(SIP/${EXTEN},20)<br>
exten => _1XX,2,VoiceMail(${EXTEN}@secretariat)<br>
exten => _2XX,1,Dial(SIP/${EXTEN},20)<br>
exten => _2XX,2,VoiceMail(${EXTEN}@usine)<br>
exten => _3XX,1,Dial(SIP/${EXTEN},20)<br>
exten => _3XX,2,VoiceMail(${EXTEN}@compta)<br>
exten => _4XX,1,Dial(SIP/${EXTEN},20)<br>
exten => _4XX,2,VoiceMail(${EXTEN}@commerce)<br>

;Numéro de la boite vocale<br>
exten => 399,1,VoiceMailMain(${CALLERID(num)}@compta,s)<br>

[commerce]<br>
exten => _1XX,1,Dial(SIP/${EXTEN},20)<br>
exten => _1XX,2,VoiceMail(${EXTEN}@secretariat)<br>
exten => _2XX,1,Dial(SIP/${EXTEN},20)<br>
exten => _2XX,2,VoiceMail(${EXTEN}@usine)<br>
exten => _3XX,1,Dial(SIP/${EXTEN},20)<br>
exten => _3XX,2,VoiceMail(${EXTEN}@compta)<br>
exten => 300,1,Dial(SIP/301&SIP/302,20)<br>
exten => 300,2,Hangup()<br>
exten => _4XX,1,Dial(SIP/${EXTEN},20)<br>
exten => _4XX,2,VoiceMail(${EXTEN}@commerce)<br>

;Numéro de la boite vocale<br>
exten => 499,1,VoiceMailMain(${CALLERID(num)}@commerce,s)<br>

[direction]<br>
exten => _1XX,1,Dial(SIP/${EXTEN},20)<br>
exten => _1XX,2,VoiceMail(${EXTEN}@secretariat)<br>
exten => _2XX,1,Dial(SIP/${EXTEN},20)<br>
exten => _2XX,2,VoiceMail(${EXTEN}@usine)<br>
exten => _3XX,1,Dial(SIP/${EXTEN},20)<br>
exten => _3XX,2,VoiceMail(${EXTEN}@compta)<br>
exten => 300,1,Dial(SIP/301&SIP/302,20)<br>
exten => 300,2,Hangup()<br>
exten => _4XX,1,Dial(SIP/${EXTEN},20)<br>
exten => _4XX,2,VoiceMail(${EXTEN}@commerce)<br>
exten => _5XX,1,Dial(SIP/${EXTEN},20)<br>
exten => _5XX,2,VoiceMail(${EXTEN}@direction)<br>

;Numéro de la boite vocale<br>
exten => 599,1,VoiceMailMain(${CALLERID(num)}@direction,s)<br>

### LEGENDE

* Les secrétaires numéros de 100 à 198 (199 => messagerie)
* Les ouvriers numéros de 200 à 298 (299 => messagerie)
* Les comptables numéros de 300 à 398 (399 => messagerie)
* Les commerciaux numéros de 400 à 498 (499 => messagerie)
* La direction numéros de 500  à 598  (599 => messagerie)

### Droits

* La secrétaire peut appeler et être appelée par tout les départements de l'entreprise
* La secrétaire à la possibilité de rediriger les appels vers un numéro spécifique 
* Les ouvriers peuvent appeler et être appelée par tout les départements de l'entreprise
* Les comptables peuvent appeler et être appelée par tout les départements de l'entreprise
* Les comptables ne peuvent pas appeler la direction
* les comptables disposent d'un numéro qui fait sonner tous les téléphones du service comptable
* Les commerciaux peuvent appeler et être appelée par tout les départements de l'entreprise
* Les commerciaux ne peuvent pas appeler la direction
* La direction peut appeler et être appelée par tout les départements de l'entreprise

* Le personnel dispose d'une messagerie personnelle