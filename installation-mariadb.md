# installation mariadb

## Installation

```shell
apt install mariadb-server mariadb-client libmariadb.dev 
```

```
apt install php-mysql
```

Pour pouvoir joindre le serveur mysql depuis d'autres IP éditer le fichier:

`nano /etc/mysql/mariadb.conf.d/50-server.cnf`

`#bind-address            = 127.0.0.1`
`bind-address            = 192.168.0.41`



## Configuration

**Fin de personnalisation de l'installation de mariadb-client**

dans une console executer: mysql_secure_installation
puis saisir un mot de passe pour root, garder les autres options par défaut.

Change the root password? [Y/n]

New password:

Re-enter new password:

Remove anonymous users? [Y/n]

Disallow root login remotely? [Y/n]

Remove test database and access to it? [Y/n]

Reload privilege tables now? [Y/n]



**Modifications pour que root puisse se connecter via phpmyadmin**

$ mysql -uroot -pmotdepasse

MariaDB [(none)]> use mysql

MariaDB [mysql]> UPDATE user SET plugin='' WHERE User='root';

MariaDB [mysql]> FLUSH PRIVILEGES;

MariaDB [mysql]> quit



```
CREATE USER 'ernesto'@'192.168.0.%' IDENTIFIED VIA mysql_native_password USING '***';
GRANT ALL PRIVILEGES ON *.* TO 'ernesto'@'192.168.0.%' REQUIRE NONE WITH GRANT OPTION MAX_QUERIES_PER_HOUR 0 MAX_CONNECTIONS_PER_HOUR 0 MAX_UPDATES_PER_HOUR 0 MAX_USER_CONNECTIONS 0;
GRANT ALL PRIVILEGES ON `domotique`.* TO 'ernesto'@'192.168.0.%' WITH GRANT OPTION;
```

## Transférer une base de données (domotique) d’un serveur d'origine A vers un nouveau serveur B

1- Sur le serveur A, exportez la base de données avec mysqldump :

`mysqldump -u root -ppassword --databases domotique > /tmp/domotique.sql`

2- Sur le serveur B, transférez le fichier vers le serveur de destination B avec rsync

`rsync -rtuvpog -e 'ssh -p port' root@192.168.0.41:/tmp/domotique.sql /tmp`

3- Sur le serveur B, importez la base

`mysql -uroot -ppassword < /tmp/domotique.sql`

## Supprimer une base de donnée

`mysql -uroot -ppassword`

`drop database domotique;`



## Ressources:

[Comment autoriser les connexions distantes dans MySQL﻿ ou MariaDB ?](https://www.it-connect.fr/activer-les-connexions-a-distance-mysql/)
