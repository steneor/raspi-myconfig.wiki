

# installation php-fpm

## Installation

Pour installer plusieurs versions de **PHP-FPM** sur **Debian 12 Bookworm**, voici les étapes à suivre :

### 1. **Ajouter le dépôt Sury (Recommandé)**

Le dépôt Sury fournit plusieurs versions de PHP maintenues à jour.

```
sudo apt update && sudo apt install -y lsb-release ca-certificates apt-transport-https software-properties-common
sudo wget -O /usr/share/keyrings/deb.sury.org-php.gpg https://packages.sury.org/php/apt.gpg
echo "deb [signed-by=/usr/share/keyrings/deb.sury.org-php.gpg] https://packages.sury.org/php $(lsb_release -sc) main" | sudo tee /etc/apt/sources.list.d/php.list
sudo apt update
```



```
# installation de phpx.x-fpm
#dabord desactivation du module php en cours dans apache2
#par exemple

#a2dismod php5.6
#systemctl restart apache2
#php ne fonctionne plus

#Installation du module libapache2-mod-fcgid
apt install libapache2-mod-fcgid

#Installation de php5.6-fpm php7.4-fpm php8.2-fpm
apt install php5.6 php5.6-fpm php5.6-{cli,mysql,imap,intl,apcu,cgi,bz2,zip,mbstring,gd,curl,xml,common,opcache,imagick} -y
apt install php7.4 php7.4-fpm php7.4-{cli,mysql,imap,intl,apcu,cgi,bz2,zip,mbstring,gd,curl,xml,common,opcache,imagick} -y
apt install php8.2 php8.2-fpm php8.2-{cli,mysql,imap,intl,apcu,cgi,bz2,zip,mbstring,gd,curl,xml,common,opcache,imagick} -y

#Activation du module Apache
a2enmod actions fcgid setenvif proxy_fcgi

#redemmarer le serveur apache
systemctl restart apache2

#ensuite activer la config php5.6-fpm php7.4-fpm php8.3-fpm
a2enconf php5.6-fpm
a2enconf php7.4-fpm
a2enconf php8.2-fpm

#redemmarer le serveur apache
systemctl restart apache2

#demarrage des services
systemctl start php5.6-fpm
systemctl start php7.4-fpm
systemctl start php8.2-fpm
```

List et choix des versions de php disponible pour la ligne de commande.

```
update-alternatives --config php
Il existe 5 choix pour l'alternative php (qui fournit /usr/bin/php).

  Sélection   Chemin           Priorité  État
------------------------------------------------------------
* 0            /usr/bin/php8.4   84        mode automatique
  1            /usr/bin/php5.6   56        mode manuel
  2            /usr/bin/php7.4   74        mode manuel
  3            /usr/bin/php8.2   82        mode manuel
  4            /usr/bin/php8.3   83        mode manuel
  5            /usr/bin/php8.4   84        mode manuel

Appuyez sur <enter> pour conserver le choix actuel [*], ou tapez le numéro de sélection :
```

Pour connaitre la version de php en cours en CLI

```
php -v
```



```
nano
<VirtualHost *:80>
        # The ServerName directive sets the request scheme, hostname and port that
        # the server uses to identify itself. This is used when creating
        # redirection URLs. In the context of virtual hosts, the ServerName
        # specifies what hostname must appear in the request's Host: header to
        # match this virtual host. For the default virtual host (this file) this
        # value is not decisive as it is used as a last resort host regardless.
        # However, you must set it for any further virtual host explicitly.
        #ServerName www.example.com

        ServerAdmin webmaster@localhost
        DocumentRoot /var/www/html

        # Available loglevels: trace8, ..., trace1, debug, info, notice, warn,
        # error, crit, alert, emerg.
        # It is also possible to configure the loglevel for particular
        # modules, e.g.
        #LogLevel info ssl:warn

        ErrorLog ${APACHE_LOG_DIR}/error.log
        CustomLog ${APACHE_LOG_DIR}/access.log combined

        <Directory /var/www/html/>
            Require all granted
            AllowOverride All
            # AllowOverride All = pour mode rewrite et autoriser les fichiers .htacces
            ## Options Indexes FollowSymLinks
            ## Options Indexes FollowSymLinks pour afficher Index of ...
        </Directory>

        <FilesMatch \.php$>
              # For Apache version 2.4.10 and above, use SetHandler to run PHP as a fastCGI process server
#             SetHandler "proxy:unix:/run/php/php5.6-fpm.sock|fcgi://localhost"
#             SetHandler "proxy:unix:/run/php/php7.4-fpm.sock|fcgi://localhost"
             SetHandler "proxy:unix:/run/php/php8.4-fpm.sock|fcgi://localhost"
        </FilesMatch>



        # For most configuration files from conf-available/, which are
        # enabled or disabled at a global level, it is possible to
        # include a line for only one particular virtual host. For example the
        # following line enables the CGI configuration for this host only
        # after it has been globally disabled with "a2disconf".
        #Include conf-available/serve-cgi-bin.conf
</VirtualHost>
```



```
Pour installer plusieurs versions de PHP-FPM sur un serveur Raspbian (basé sur Debian), voici les étapes à suivre :
Étapes

**1. Mettre à jour votre système**

Avant de commencer, assurez-vous que votre système est à jour :

> sudo apt update && sudo apt upgrade

**2. Ajouter le dépôt PPA d'Ondrej pour PHP (pour Debian/Raspbian)**

Le dépôt PPA d'Ondrej propose plusieurs versions de PHP. Utilisez les commandes suivantes pour l'ajouter et mettre à jour les listes de paquets :

> sudo apt install -y software-properties-common
> sudo add-apt-repository ppa:ondrej/php
> sudo apt update

    Note : Si vous rencontrez des problèmes en ajoutant le PPA sur Raspbian, vous pouvez utiliser le dépôt officiel de Debian pour PHP. Le PPA d'Ondrej peut parfois ne pas être compatible avec toutes les versions de Raspbian.

**3. Installer les versions PHP-FPM souhaitées**

Vous pouvez installer plusieurs versions de PHP-FPM indépendamment. Par exemple :

> sudo apt install php7.4-fpm
> sudo apt install php8.0-fpm
> sudo apt install php8.1-fpm

Chaque version de PHP-FPM sera installée comme un service distinct (php7.4-fpm, php8.0-fpm, etc.).

**4. Configurer Nginx (ou Apache) pour utiliser la version souhaitée de PHP-FPM**
**Avec Nginx**

    Ouvrez la configuration de votre site dans Nginx, typiquement située dans /etc/nginx/sites-available/ :

> sudo nano /etc/nginx/sites-available/default

Modifiez le bloc de configuration location ~ \.php$ pour utiliser le socket de la version de PHP souhaitée. Par exemple, pour PHP 7.4 :

    server {
        listen 80;
        server_name example.com;
    
        root /var/www/html;
        index index.php index.html index.htm;
    
        location ~ \.php$ {
            include snippets/fastcgi-php.conf;
            fastcgi_pass unix:/var/run/php/php7.4-fpm.sock;  # Pour PHP 7.4
            # ou
            # fastcgi_pass unix:/var/run/php/php8.0-fpm.sock;  # Pour PHP 8.0
        }
    }

Sauvegardez et fermez l’éditeur, puis redémarrez Nginx pour appliquer la configuration :

> sudo systemctl restart nginx

**Avec Apache**

Pour Apache, vous pouvez utiliser les modules PHP ou spécifier un pool PHP-FPM par version. Utilisez les commandes suivantes pour activer le module PHP souhaité :

> sudo a2dismod php7.4
> sudo a2enmod php8.0
> sudo systemctl restart apache2

**5. Vérifiez les installations**

Vous pouvez tester chaque version de PHP-FPM en créant un fichier info.php dans votre répertoire web :

    <?php
    phpinfo();
    ?>

Accédez ensuite à http://votre-ip/info.php pour vérifier la version de PHP en cours d’utilisation.

**6. Gestion en ligne de commande**

Pour basculer entre les versions de PHP en ligne de commande, vous pouvez utiliser update-alternatives :

> sudo update-alternatives --install /usr/bin/php php /usr/bin/php7.4 74
> sudo update-alternatives --install /usr/bin/php php /usr/bin/php8.0 80
> sudo update-alternatives --install /usr/bin/php php /usr/bin/php8.1 81
> sudo update-alternatives --config php

Cela vous permet de sélectionner la version PHP par défaut pour les commandes CLI.

**Conclusion**
Avec cette configuration, chaque version de PHP-FPM fonctionnera en parallèle, et vous pourrez choisir la version de PHP que chaque site utilise individuellement en configurant le socket correspondant dans votre serveur web.
```

## Configuration

## Ressources:

https://think.unblog.ch/en/multiple-php-fpm-versions-with-apache-on-debian-12/



