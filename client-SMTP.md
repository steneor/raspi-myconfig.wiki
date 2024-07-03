# client SMTP

Le client ssmtp est obsolète , il faut préférer msmtp.

**installez les paquets**

```
apt install msmtp msmtp-mta bsd-mailx
```

**configuration**

```
nano /etc/msmtprc
# Exemple pour free.   L'utilisation du port 25 est une liaison non sécurisée nécessitant d'installer aussi bsd-mailx
free1 non testé
account        free1
tls            off
auth           off
port           25
host           smtp.free.fr
from           Me1@free.fr
user           You@free.fr
password       Celui définit dans la messagerie free pour You

account free2
auth           on
tls            on
tls_starttls   on
auto_from      off
add_missing_from_header on
port           587
#port           465
host           smtp.free.fr
from           root@domaine.com
user           You@free.fr
password       Celui définit dans la messagerie free pour You


# Définir le compte par défaut free1 ou free2
account default : free2

# Map local users to mail addresses
aliases /etc/aliases
```

```
nano /etc/aliases
root:machin@free.fr
```

**Vérifiez que sendmail est lié à msmtp** 

```
ls -la /usr/sbin/sendmail
lrwxrwxrwx 1 root root 12 nov.  28  2016 /usr/sbin/sendmail -> ../bin/msmtp
```

**Test** 

```
echo 'message test' | mail -s "sujet" phil@free.fr
echo -e "Subject: Test Mail\r\n\r\nThis is a test mail" |msmtp --debug --from=user@domaine.com -t destinataire@free.fr
echo "Testing msmtp from ${HOSTNAME} with mail command" | mail -s "hi root" root
```



## Ressources:

https://quick-tutoriel.com/installer-un-client-smtp-sous-linux/

Documentation officiel msmtp: https://marlam.de/msmtp/msmtp.html

https://doc.ubuntu-fr.org/msmtp

https://doc.ubuntu-fr.org/tutoriel/comment_envoyer_un_mail_par_smtp_en_ligne_de_commande

https://www.yakati.com/art/envoyer-des-mails-depuis-un-serveur-avec-msmtp.html

http://www.linuxcertif.com/man/1/mail/



