Il est possible de faire tourner un serveur APACHE2 directement sur Home Assistant, de manière à héberger le programme TIKO.PHP, voici une procédure qui fonctionne.

L'idéer est d'installer cet add-on : https://github.com/FaserF/hassio-addons/tree/master/apache2 pour servir les pages web.

*** Pour y parvenir, vous devez avoir installé au préalable les Addons suivant :
	- File editor
	- Terminal & SSH

**Pour installer l'ADD-ON Apache2:**
	
1. Ajouter le repository sur HAOS, en cliquant ici : https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FFaserF%2Fhassio-addons, puis modifier l'URL de son serveur HA (en oubliant pas le port 8123)

2. Une fenêtre de votre H.A s'ouvre avec l'URL "https://github.com/alexbelgium/hassio-addons", faire entrée pour valider l'ajout puis fermer la popup

3. Depuis la page "Add-on store" (normallement en dessous), rechercher "Apache2 minimal with MariaDB Client",  et cliquer sur le bouton "**INSTALL**"
	
	

**Ensuite, configurez l'ADD-ON :**

1.  Ouvrir l'Add-on "File editor", et créer dans le dossier courant (config/) un nouveau fichier "tiko.php", dans lequel il faut coller l'ensemble du contenu de la dernière version du fichier tiko.php, puis enregistrer le fichier
	
2. Ouvrir l'ADD-on "Terminal & SSH", et saisir les unes à la suite des autres les commandes suivantes :
	```
	mkdir share/htdocs
	touch share/htdocs/index.php
	mkdir share/htdocs/tiko
	mv config/tiko.php share/htdocs/tiko/
	chmod 777 share/htdocs/tiko
	```

3. Ouvrir l'onglet **configuration** de l'add-on "*Apache2 Minimal with MariaDB Client*", et modifier les infos suivantes :
	```
	website name : Tiko (ou autre..)
	ssh : à désactiver si vous ne voyez pas de quoi il s'agit
	```
	puis cliquer sur SAVE

4.  Basculez sur l'onglet **Info** de l'add-on *Apache2*, et cliquez sur **START**, normallement il devrait se lancer (visible par l'icone verte en haut à droite de la page)

L'URL d'installation du package TIKO devrait ensuite être disponible via : http://votreip/tiko/tiko.php


