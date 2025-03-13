# Logwatch

## Installation

```
apt install logwatch
```

## Configuration

La customisation de logwatch se fait dans le fichier /usr/share/logwatch/default.conf/logwatch.conf mais il est conseillé de  le copier et de réaliser dans le fichier de copie les adaptations :

```
cp /usr/share/logwatch/default.conf/logwatch.conf /etc/logwatch/conf/logwatch.conf
```

```
nano /etc/logwatch/conf/logwatch.conf
#rajouter par raspi_myconfig
Output = mail
MailFrom = root@domaine.com
Detail = Low    # Low ou Med ou High ou valeur de 0 à 10
```

```
mkdir /var/cache/logwatch
```

## Ressources:

https://webdevpro.net/installation-et-parametrage-logwatch/#section3

https://doc.ubuntu-fr.org/logwatch