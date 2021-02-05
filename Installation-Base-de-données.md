## Installation du service :
* curl -o download.sh https://raw.githubusercontent.com/ReseauEntrepriseGroupeB/Mail/main/bdd/download.sh 
* chmod 777 download.sh
* ./download.sh
* docker-compose up -d
* docker exec -i db mysql -umailuser --password=”user1234” mailserver < sql-scripts/db-init.sql

## Vérification du service :
* docker exec -it db bash -l
* mysql -u mailuser -p
* user1234
* show databases;
* use mailserver;
* show tables;

A ce stade-ci, il devrait y avoir ces 3 tables :

<p align="center">
   <img align="center" src="https://github.com/ReseauEntrepriseGroupeB/Mail/blob/main/documents/databasesSchema.png">
<p/>