## Mise en place de la base de données : 

* ### Créer et build notre image : 

<p align="center">
   <img align="center" src="https://github.com/ReseauEntrepriseGroupeB/Mail/blob/main/documents/buildImage.png">
<p/>

* ### Pull notre image : 

<p align="center">
   <img align="center" src="https://github.com/ReseauEntrepriseGroupeB/Mail/blob/main/documents/pullImage.png">
<p/>

* ### Configuration du docker-compose : 

<p align="center">
   <img align="center" src="https://github.com/ReseauEntrepriseGroupeB/Mail/blob/main/documents/dockerCompose.png">
<p/>

* ### Configuration d'un download.sh afin de télécharger tout les fichiers nécessaire : 

 1. curl -o docker-compose.yml https://raw.githubusercontent.com/ReseauEntrepriseGroupeB/Mail/main/bdd/docker-compose.yml
 2. mkdir sql-scripts
 3. curl -o sql-scripts/db-init.sql https://raw.githubusercontent.com/ReseauEntrepriseGroupeB/Mail/main/bdd/sql-scripts/db-init.sql 