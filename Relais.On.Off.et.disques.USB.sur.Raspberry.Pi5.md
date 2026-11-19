# Notice : relais On/Off et disques USB sur Raspberry Pi 5

*Raspberry Pi 5 sous Debian 12, Apache + PHP-FPM 8.4. Application web `onoff` qui pilote des relais par GPIO et monte/démonte des disques USB.*

## 1. Principe à retenir

PHP-FPM est lancé par systemd dans un « bac à sable » qui cause deux problèmes :

1. **Pas d'accès aux périphériques** (GPIO), à cause de `PrivateDevices=true` (réglage par défaut du paquet).
2. **Espace de montage privé** : un `mount` lancé depuis PHP, même avec `sudo`, réussit mais reste invisible pour le reste du système. Pour le vérifier : `readlink /proc/1/ns/mnt` et `readlink /proc/$(pgrep -o php-fpm8.4)/ns/mnt` donnent deux valeurs différentes.

Solution retenue :

- un override systemd minimal (`PrivateDevices=false`) pour le GPIO ;
- des services systemd dédiés (`mount-*.service`, `umount-*.service`) qui font les montages en dehors du bac à sable ;
- une règle polkit qui autorise uniquement `www-data` à démarrer ces quatre services ;
- des scripts bash qui appellent `systemctl start …` au lieu de `sudo mount`. Aucune règle sudoers n'est nécessaire pour les montages.

## 2. Prérequis

- Apache, PHP-FPM 8.4, et `ntfs-3g` (fournit `ntfsfix`, utile pour le disque NTFS) :

```bash
sudo apt install apache2 php8.4-fpm ntfs-3g polkitd
```

- La commande `gpio` utilisée par les scripts (`/usr/bin/gpio`), installée comme avant.
- Les scripts bash dans `/var/www/html/onoff/lib/bash/`, exécutables (`chmod +x`), avec `#!/bin/bash` en toute première ligne (le `#` est indispensable).

## 3. Identifier les disques

```bash
lsblk -f
```

Toujours utiliser l'**UUID**, jamais `/dev/sdX` : les noms `sda`, `sdb`, `sdc` changent selon l'ordre de détection.

UUID connus à ce jour (à vérifier si un disque est changé) :

| Disque | Type | UUID |
| --- | --- | --- |
| sauvegarde | ext4 | `8955c540-b832-4c60-a51a-e23562e173dd` |
| logiciels (INTENSO) | NTFS | `F606E62706E5E917` |

Créer les points de montage :

```bash
sudo mkdir -p /media/sauvegarde /media/logiciels
```

## 4. Entrées `/etc/fstab`

```
#montage disque de sauvegarde
UUID=8955c540-b832-4c60-a51a-e23562e173dd  /media/sauvegarde  ext4   defaults,nofail,x-systemd.device-timeout=10  0  2

#montage disque logiciels (NTFS, pilote noyau ntfs3)
UUID=F606E62706E5E917  /media/logiciels  ntfs3  defaults,nofail,x-systemd.device-timeout=10  0  0
```

Si un programme sous `www-data` doit **écrire** sur le disque NTFS, ajouter `uid=33,gid=33` dans les options (NTFS n'a pas de permissions Unix : tout se règle au montage, et sans cela tout appartient à root).

Puis :

```bash
sudo systemctl daemon-reload
```

## 5. Override systemd de PHP-FPM (accès GPIO)

```bash
sudo mkdir -p /etc/systemd/system/php8.4-fpm.service.d
sudo tee /etc/systemd/system/php8.4-fpm.service.d/override.conf > /dev/null << 'EOF'
[Service]
PrivateDevices=false
EOF

sudo systemctl daemon-reload
sudo systemctl restart php8.4-fpm
systemctl show php8.4-fpm -p PrivateDevices
```

La dernière commande doit afficher `PrivateDevices=no`. **Ne rien ajouter d'autre** : ne pas désactiver les autres protections du service, c'est inutile et ça affaiblit le serveur. Ne jamais modifier le fichier original dans `/lib/systemd/system/` (écrasé à chaque mise à jour du paquet).

## 6. Services systemd de montage et démontage

### Disque de sauvegarde (ext4)

```bash
sudo tee /etc/systemd/system/mount-sauvegarde.service > /dev/null << 'EOF'
[Unit]
Description=Monte le disque de sauvegarde

[Service]
Type=oneshot
ExecStart=/usr/bin/mount /media/sauvegarde
EOF

sudo tee /etc/systemd/system/umount-sauvegarde.service > /dev/null << 'EOF'
[Unit]
Description=Demonte le disque de sauvegarde

[Service]
Type=oneshot
ExecStart=/usr/bin/umount /media/sauvegarde
EOF
```

### Disque logiciels (NTFS)

Le montage efface d'abord le flag « dirty » (voir le compromis au paragraphe 10) :

```bash
sudo tee /etc/systemd/system/mount-logiciels.service > /dev/null << 'EOF'
[Unit]
Description=Monte le disque logiciels

[Service]
Type=oneshot
ExecStartPre=-/usr/bin/ntfsfix -d /dev/disk/by-uuid/F606E62706E5E917
ExecStart=/usr/bin/mount /media/logiciels
EOF

sudo tee /etc/systemd/system/umount-logiciels.service > /dev/null << 'EOF'
[Unit]
Description=Demonte le disque logiciels

[Service]
Type=oneshot
ExecStart=/usr/bin/umount /media/logiciels
EOF

sudo systemctl daemon-reload
```

Le `-` devant `ntfsfix` fait ignorer son éventuelle erreur : le montage est tenté dans tous les cas.

## 7. Règle polkit (autorise www-data sur ces 4 services)

```bash
sudo tee /etc/polkit-1/rules.d/49-www-data-mount.rules > /dev/null << 'EOF'
polkit.addRule(function(action, subject) {
    var allowedUnits = [
        "mount-sauvegarde.service",
        "umount-sauvegarde.service",
        "mount-logiciels.service",
        "umount-logiciels.service"
    ];
    if (action.id == "org.freedesktop.systemd1.manage-units" &&
        allowedUnits.indexOf(action.lookup("unit")) !== -1 &&
        subject.user == "www-data") {
        return polkit.Result.YES;
    }
});
EOF

sudo systemctl restart polkit
```

Pour ajouter un autre disque plus tard : créer ses deux services et ajouter leurs noms dans la liste `allowedUnits`.

## 8. Scripts bash des relais

Principe : le script d'allumage active le relais, attend que le disque démarre, puis demande le montage. Le script d'extinction **démonte d'abord**, puis seulement coupe le relais.

Allumage (exemple du disque de sauvegarde, relais sur gpio 7) :

```bash
#!/bin/bash
# Monostable sur gpio 7
/usr/bin/gpio write 7 0
sleep 0.5s
/usr/bin/gpio write 7 1
sleep 15s
/usr/bin/systemctl start mount-sauvegarde.service
```

Extinction (même principe pour les deux disques ; garder les lignes `gpio` propres à chaque relais) :

```bash
#!/bin/bash
/usr/bin/systemctl start umount-sauvegarde.service
sleep 2
# ensuite seulement : les lignes gpio existantes qui coupent le relais
```

Pour le disque logiciels : remplacer par `mount-logiciels.service` / `umount-logiciels.service` et utiliser le gpio de ce relais.

## 9. Tests (dans cet ordre)

D'abord en ligne de commande, **en tant que www-data**, sans passer par PHP :

```bash
sudo -u www-data systemctl start mount-sauvegarde.service
mount | grep sauvegarde
sudo -u www-data systemctl start umount-sauvegarde.service
mount | grep sauvegarde
```

Puis la même chose pour `logiciels`. Le disque doit apparaître dans `mount` après le montage et disparaître après le démontage. Seulement ensuite, tester depuis l'interface web, et vérifier :

```bash
mount | grep -E 'sauvegarde|logiciels'
tail -30 /var/log/apache2/error.log
```

## 10. Point d'attention : le flag « dirty » NTFS

Quand un disque NTFS est coupé alors qu'il est monté, NTFS le marque « sale » et le pilote `ntfs3` refuse ensuite de le monter (message `volume is dirty and "force" flag is not set!` dans `dmesg`). Correction manuelle :

```bash
sudo ntfsfix -d /dev/disk/by-uuid/F606E62706E5E917
```

`ntfsfix -d` remet seulement le flag à zéro, il ne vérifie pas le disque. L'effacer automatiquement à chaque montage (comme dans le service du paragraphe 6) fait disparaître le signal d'alarme : acceptable pour un disque de logiciels (fichiers remplaçables), à éviter pour des données irremplaçables. Dans tous les cas, **toujours démonter avant de couper le relais**.

## 11. Code PHP : l'erreur « Undefined array key 0 »

Depuis PHP 8.0, lire une clé inexistante donne un avertissement visible (avant, c'était une notice silencieuse). Avec `exec()`, `$res` reste vide si le script ne produit aucune sortie. Fonction unique et robuste pour lire l'état d'un relais :

```php
function read_(int $id): int {
    static $scriptMap = [
        0 => 29, 1 => 28, 2 => 2, 3 => 3,
        4 => 4, 5 => 5, 6 => 27, 7 => 23,
    ];
    if (!isset($scriptMap[$id])) {
        error_log("read_: id inconnu ($id)");
        return 1;
    }
    $script = sprintf('/var/www/html/onoff/lib/bash/read_%d.sh', $scriptMap[$id]);
    exec($script . ' 2>&1', $res, $rval);
    if ($rval !== 0 || !isset($res[0])) {
        error_log("read_($id): echec exec sur $script, rval=$rval, sortie=" . implode(' | ', $res));
        return 1;
    }
    // si $res[0] = 1 alors le relais est OFF
    return $res[0] ? 0 : 1;
}
```

Autres corrections faites dans `index.php` : appeler `read_(2)`… et non `read_2()`, fermer les balises `<img ...>`, et écrire `"<td align=\"center\">" . $i . "<br>" . $tab_type[$i] . "</td>"` (le `.$i.` dans la chaîne s'affichait littéralement).

## 12. Dépannage : symptôme, cause, solution

| Symptôme | Cause | Solution |
| --- | --- | --- |
| `Undefined array key 0` | `exec()` n'a rien renvoyé (PHP ≥ 8.0 signale la clé absente) | `isset($res[0])` et capture de `2>&1` pour voir l'erreur réelle |
| `exec` échoue (rval=1, sortie vide) alors que le script marche en terminal | `PrivateDevices=true` bloque le GPIO | Override du paragraphe 5 |
| `mount` renvoie 0 mais le disque n'apparaît pas | PHP-FPM est dans un espace de montage privé | Services systemd + polkit (paragraphes 6 et 7), pas de `sudo mount` depuis PHP |
| Règle sudoers sans effet | Lignes commentées par `#`, ou fichier de `/etc/sudoers.d/` pas en mode `0440` (`sudo visudo -c` le signale) | Inutile avec polkit ; si besoin : `chmod 0440` |
| NTFS : « wrong fs type, bad option, bad superblock » | Volume « dirty » (voir `dmesg`) | `ntfsfix -d` (paragraphe 10) |
| NTFS monté via `ntfs-3g` puis démonté aussitôt | `ntfs-3g` est un démon FUSE tué par systemd à la fin du service `oneshot` | Ajouter `KillMode=process`, ou utiliser le pilote noyau `ntfs3` (cas actuel, rien à faire) |
| Disque NTFS en lecture seule pour www-data | Monté avec `uid=0,gid=0` | `uid=33,gid=33` dans l'entrée fstab |

## 13. Pistes essayées qui ne marchent pas (à ne pas refaire)

- `sudo mount` depuis le script lancé par PHP : réussit dans l'espace de montage privé de PHP-FPM, invisible ailleurs.
- Désactiver une à une les protections systemd de PHP-FPM : inutile et dangereux.
- Montage automatique au branchement via `/etc/fstab` seul : peu fiable pour un disque alimenté à la demande. Le service dédié est la bonne approche.

## 14. Commandes de diagnostic utiles

```bash
systemctl show php8.4-fpm -p PrivateDevices          # doit afficher no
systemctl cat php8.4-fpm                              # fichier d'origine + override
readlink /proc/1/ns/mnt                               # à comparer avec celui de php-fpm
sudo -u www-data systemctl start mount-sauvegarde.service
journalctl -u mount-logiciels.service -n 20 --no-pager
dmesg | tail -20
lsblk -f
mount | grep -E 'sauvegarde|logiciels'
```
