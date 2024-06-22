# installation phpmyadmin

## Installation

```shell
apt install phpmyadmisn
```

## Configuration

```shell
nano /etc/phpmyadmin/config.inc.php

// Rajouter par raspi-myconfig
$sessionDuration = 60*60*24*7;
ini_set('session.gc_maxlifetime', $sessionDuration);
$cfg['LoginCookieValidity'] = $sessionDuration;
```

## outils

**Activer ou désactiver phpmyadmin** /etc/int.d/phpmyadmin start | stop | status

```shell
#!/bin/bash
if [ "$1" = "start" ];then
  chmod 755 /usr/share/phpmyadmin
  echo "starting phpmyadmin -> autorise acces au repertoire: chmod 755 /usr/share/phpmyadmin"
exit 0
fi

if [ "$1" = "stop" ];then
  chmod 000 /usr/share/phpmyadmin
  echo "stoping phpmyadmin -> interdire acces au repertoire: chmod 000 /usr/share/phpmyadmin"
exit 0
fi

if [ "$1" = "status" ];then
        perms=$(stat -c %a "/usr/share/phpmyadmin")
        if [ $perms = 0 ];then
                echo "phpmyadmin is disabled"
        fi
        if [ $perms = 755 ];then
                echo "phpmyadmin is enabled"
        fi
exit 0
fi
echo "usage phpmyadmin start | stop | status"
exit 0
## 
```

```shell
chmod +744 /etc/init.d/phpmyadmin
```

## Ressources:

https://docs.phpmyadmin.net/fr/latest/setup.html

https://docs.phpmyadmin.net/fr/latest/intro.html
