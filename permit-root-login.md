# Permit root login

## Installation:

```

```

## Configuration:

Editer le fichier /etc/ssh/sshd_config puis vérifier que:

​	PermitRootLogin yes. (authentification par mot de passe)

​	-ou- -et-

​	PubkeyAuthentication yes (authentification également par clé)

​	PermitRootLogin without-password. (authentification uniquement par clé)



Changer le port d'écoute:

PORT 57117

puis relancer le service: systemctl restart sshd

## Ressources:

[Changer de port ssh](https://www.hostinger.com/tutorials/how-to-change-ssh-port-vps?utm_campaign=Generic-Tutorials-DSA|NT:Se|LO:FR-EN&utm_medium=ppc&gad_source=1&gclid=CjwKCAjwp8--BhBREiwAj7og1_cxvEVlSqSbAwNsT27kD-wjO3ssdEpNz_7MBab1Noy_nboI3UJ32xoC6ZwQAvD_BwE)



