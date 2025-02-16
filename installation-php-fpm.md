# installation php-fpm

## Installation

```
root@PI4:~ # cat install_php-fpm/install_php-fpm.sh`

`#installation de phpx.x-fpm`
`#dabord desactivation du module php en cours dans apache2`
`#par exemple`

`#a2dismod php5.6`
`#systemctl restart apache2`

`#php ne fonctionne plus`



`#Installation du module libapache2-mod-fcgid`
`apt install libapache2-mod-fcgid`

`#Installation de php5.6-fpm php7.4-fpm php8.3-fpm`
`apt install php5.6-fpm`
`apt install php7.4-fpm`
`apt install php8.3-fpm`

`#Activation du module Apache`
`a2enmod actions fcgid setenvif proxy_fcgi`


`#redemmarer le serveur apache`
`systemctl restart apache2`

`#ensuite activer la config php5.6-fpm php7.4-fpm php8.3-fpm`
`a2enconf php5.6-fpm`
`a2enconf php7.4-fpm`
`a2enconf php8.3-fpm`

`#redemmarer le serveur apache`
`systemctl restart apache2`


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

