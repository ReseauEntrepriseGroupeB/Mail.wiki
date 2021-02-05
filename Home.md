
1. [Mail Server](https://github.com/Frodon001/2tl2AdminGr9/wiki/Installation-des-Services)
     * [Installation Mail](https://github.com/Frodon001/2tl2AdminGr9/wiki/Installation-MAIL)

### Voici la première procédure d'installation que nous avions effectué sur notre vps `51.178.41.95` : 

<details><summary> Liste des Commandes pour l’installation de postfix, dovecot et mysql </summary>
   <p>

  ` sudo apt-get install postfix postfix-mysql dovecot-core dovecot-imapd dovecot-pop3d dovecot-lmtpd dovecot-mysql mysql-server`

`sudo mysql_secure_installation`

`sudo mysqladmin -u root -p create mailserver`

`sudo mysql -u root -p`

* Ensuite une fois connecté à mysql éxécutez le script postfix.sql se trouvant dans le dossier `MAIL/database_postfix/sql-scripts/postfix.sql` de ce repository

* Dans le répertoire /etc/postfix remplacez la configuration du fichier main.cf par celle se trouvant dans le dossier `Mail/postfix` de ce repository

* Faites de même pour les fichiers mysql-virtual-mailbox-domains.cf, mysql-virtual-mailbox-maps.cf, mysql-virtual-alias-maps.cf, mysql-virtual-email2email.cf et master.cf

* Redémarrez les service postfix : `/etc/init.d/postfix restart`

* Vérifiez les fichiers logs pour être sur qu'il n'y a pas d’erreurs :
`cat /var/logs/syslog`

* Exécutez les commandes :
`sudo chmod -R o-rwx /etc/postfix`
`sudo mkdir -p /var/mail/vhosts/wt2-9.ephec-ti.be`
`sudo groupadd -g 5000 vmail`
`sudo useradd -g vmail -u 5000 vmail -d /var/mail`
`sudo chown -R vmail:vmail /var/mail`

* Dans le répertoire /etc/dovecot/conf.d remplacez les fichiers 10-auth.conf, fichier 10-ssl.conf, auth-sql.conf.ext par celui se trouvant dans le dossier Mail/dovecot de ce repository

* Dans le répertoire /etc/dovecot/ remplacez le fichier dovecot-sql.conf.ext par celui se trouvant dans le dossier Mail/dovecot de ce repository

* Exécutez les commandes :
`sudo chown -R vmail:dovecot /etc/dovecot`
`sudo chmod -R o-rwx /etc/dovecot`

* Redémarrez les service dovecot : 
`/etc/init.d/dovecot restart`
  
  </p> </details>