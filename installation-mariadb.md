# installation mariadb

## Installation

```shell
apt install mariadb-server mariadb-client libmariadb.dev 
```

```
apt install php-mysql
```

## Configuration

**Fin de personnalisation de linstallation de mariadb-client**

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



## Ressources:

