Le serveur web est un container Docker basé sur une image Ubuntu, où est installé un paquetage Apache2. Apache2 a été configuré afin de pouvoir donner l'accès à plusieurs sites web différents, qui sont tous situés sur la même machine (Virtual Hosting).
Notre serveur donne accès à 3 sites :
	•	un site de présentation, accessible à l'adresse suivante : www.wt9.ephec-ti.be
	•	un site de e-commerce, accessible à l'adresse suivante : b2b.wt9.ephec-ti.be
	•	une plateforme intranet, accessible à l'adresse suivante : intranet.wt9.ephec-ti.be 
/!/ c'est le serveur qui gère l'accès aux différentes ressources disponible sur base de l'adresse internet /!/
Le site de présentation est un site codé en html.
Le site de e-commerce est un site code en php avec une connexion PDO à une base de donnée Mysql
L'intranet est un site codé en html.
