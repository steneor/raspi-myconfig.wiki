## Obtenir un certificat SSL (Let' Encrypt)

1) Activation du module ssl

   ```
   a2enmod ssl
   systemctl restart apache2
   ```
   
2) Installation du client Cerbot
   
   ```
   apt install python3-certbot-apache
   ```

3) Demande du certificat avec certbot

   ```
    certbot --apache
   ```

   

## Quelques docs utiles

[Get SSL Certificats](https://www.server-world.info/en/note?os=Debian_12&amp;p=ssl&amp;f=2)

[Certbot Installation Guide on Debian 12](https://shape.host/resources/certbot-installation-guide-on-debian-12)

## Ressources

[https://www.youtube.com/watch?v=duzl4IWZtZc](https://www.youtube.com/watch?v=duzl4IWZtZc)
