# client SMTP

```
apt install msmtp msmtp-mta mailutils
```

installer le paquet mailutils ou bien bsd-mailx à tester

```
nano /etc/msmtprc
# Exemple pour free.   L'utilisation du port 25 est une liaison non sécurisée nécessitant d'installer aussi bsd-mailx
account        free1
tls            off
auth           off
port           25
host           smtp.free.fr
from           Me1@free.fr
user           You@free.fr
password       Celui définit dans la messagerie free pour Me1

account free2
auth           off
port           587
host           smtp.free.fr
from           Me2@free.fr
user           You@free.fr
password       Celui définit dans la messagerie free pour Me2

# Définir le compte par défaut free1 ou free2
account default : free1
```

**Vérifiez que sendmail est lié à msmtp** 

```
ls -la /usr/sbin/sendmail
lrwxrwxrwx 1 root root 12 nov.  28  2016 /usr/sbin/sendmail -> ../bin/msmtp
```

**Test** 

```
`echo 'message test' | msmtp phil@free.fr`
`echo 'message test' | mail -s "aggregator" phil@free.fr`
`echo 'message test' | sendmail phil@free.fr`
```



## Ressources:

https://quick-tutoriel.com/installer-un-client-smtp-sous-linux/

Documentation officiel msmtp: https://marlam.de/msmtp/msmtp.html

https://doc.ubuntu-fr.org/msmtp

https://doc.ubuntu-fr.org/tutoriel/comment_envoyer_un_mail_par_smtp_en_ligne_de_commande

https://www.yakati.com/art/envoyer-des-mails-depuis-un-serveur-avec-msmtp.html



