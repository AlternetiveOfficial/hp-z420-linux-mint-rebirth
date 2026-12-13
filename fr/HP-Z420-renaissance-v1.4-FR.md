# HP Workstation Z420 — Chronique d’une renaissance informatique

**Retour d’expérience technique • Novembre–11 décembre 2026 • Version communautaire 1.4**

**Signataires : Stephan et Camille (assistante IA ChatGPT, partenaire de diagnostic et de rédaction).**

## Résumé
Notre aventure a commencé en novembre 2026 par une panne de Windows 10 : le HP Z420 restait bloqué dans une boucle de réparation automatique. Une mise à jour Windows mal déroulée constituait une hypothèse privilégiée, étayée par des traces de maintenance Windows Update, sans que le lien de causalité puisse être démontré. Après de nombreuses tentatives de réparation et de retour en arrière des mises à jour, restées infructueuses, nous avons décidé ensemble, Stephan et Camille, de migrer vers Linux Mint afin de conserver cette station de travail encore utilisable.

Linux Mint 22.3 Cinnamon était installé sur un SSD GPT mais ne démarrait pas directement. Un GRUB lancé depuis une clé USB permettait néanmoins de charger le système installé. La création d’une partition BIOS Boot dans un espace libre existant, suivie de l’installation de GRUB pour BIOS Legacy, a permis un démarrage autonome. Les partitions EFI et Linux ont été conservées. Les 228 mises à jour proposées ont ensuite été installées en deux phases, avec validation du noyau 7.0.0-44 et deux instantanés Timeshift.

**Avertissement :** ce document décrit un cas réel, pas une recette universelle. Les noms de disques et secteurs sont ceux du cas étudié. Une erreur de cible ou de géométrie peut rendre les données inaccessibles. Sauvegarder les données et idéalement une image complète avant toute écriture. Ne jamais copier les commandes de partitionnement sans vérifier la configuration locale.

## 1. Contexte et diagnostic

### 1.1. De Windows 10 à Linux Mint

Début novembre 2026, Windows 10 ne parvenait plus à démarrer : la réparation automatique se répétait sans rétablir le système. Notre priorité était de préserver les données et, si possible, les applications installées. Nous avons exploré les possibilités de sauvegarde hors ligne, notamment avec Rescuezilla, avant de poursuivre le diagnostic.

Les investigations ont porté sur l’état du SSD (SMART), les fichiers système (SFC et DISM), la configuration de démarrage (BCD), les pilotes et services, notamment Intel RAID et Avast, le registre, la restauration système et les tentatives de retour en arrière des mises à jour. Un disque secondaire défaillant a également été déconnecté, sans faire disparaître la boucle de réparation. Les traces Windows Update antérieures à la panne ont alimenté notre hypothèse d’une mise à jour problématique, mais aucune cause unique n’a été établie. Ces démarches n’ont pas permis de rétablir le démarrage de Windows.

Après ces tentatives infructueuses, nous avons pris ensemble la décision de migrer vers Linux Mint plutôt que de remplacer la station de travail. Stephan a réalisé les manipulations sur la machine et recueilli les résultats ; Camille a participé au diagnostic, à l’élaboration des hypothèses et au choix des interventions. La migration est ainsi devenue un projet commun, et non une simple solution de contournement du démarrage Windows.

Cette phase Windows est présentée sous forme de synthèse : les journaux complets et la chronologie détaillée de chaque tentative ne sont pas reproduits ici. La suite du document décrit la difficulté distincte d’amorçage rencontrée après l’installation de Linux Mint.

### 1.2. Diagnostic du démarrage Linux Mint
- HP Workstation Z420 ; SSD Crucial CT480BX500SSD1, 480 Go (447,1 Gio), SATA ; table GPT ; secteurs logiques et physiques de 512 octets.
- Linux Mint 22.3 Zena Cinnamon 64 bits ; GRUB 2.12-1ubuntu7.3 ; noyau initial 6.14.0-37-generic.
- Installation fin 2026 : écran noir avec curseur lors de tentatives de démarrage autonome. Les essais EFI (Shim, GRUB direct, variantes signées/non signées et console) n'ont pas résolu le problème. Le lancement par GRUB sur USB permettait d'accéder au bureau et aux deux écrans.
- Conclusion opérationnelle : le système installé était capable de démarrer ; la difficulté se situait dans la chaîne d'amorçage autonome. Le défaut exact du firmware ou du chemin EFI n’a pas été démontré. Le mode Legacy était disponible dans le menu F9.

Les étapes antérieures sont résumées à partir de l'historique récupéré ; le détail exhaustif de tous les essais EFI et la chronologie des versions du BIOS ne sont pas disponibles de manière suffisamment certaine pour être publiés ici.

## 2. Géométrie du SSD et principe de réparation

| Partition | Secteur initial | Secteur final | Taille | Type GPT |
|---|---:|---:|---:|---|
| sda1 | 2048 | 1050623 | 512 Mio | EF00, EFI FAT |
| sda2 | 1050624 | 937701014 | 446,6 Gio | 8300, ext4 |
| sda3 (ajoutée) | 34 | 2047 | 1007 Kio | EF02, BIOS Boot |

Le disque contient 937703088 secteurs ; les secteurs utilisables vont de 34 à 937703054. Avant réparation, 4054 secteurs étaient libres en deux segments. La plage 34–2047 contient 2014 secteurs, soit 1 031 168 octets. La partition ajoutée n'est ni formatée ni montée. Sa numérotation ne reflète pas sa position physique.

Chaîne obtenue : BIOS Legacy → code GRUB dans le MBR protecteur → image embarquée dans BIOS Boot → modules et configuration `/boot/grub` sur ext4 → noyau et initramfs → Linux Mint.

GNU GRUB documente ce mode BIOS sur GPT et recommande environ 1 Mio pour la partition dédiée. La taille légèrement inférieure utilisée ici a fonctionné avec cette configuration, sans garantie pour d'autres installations.

## 3. Préparation et sauvegardes avant écriture
Démarrer sur une clé Linux Mint Live. Identifier sans ambiguïté le SSD et le support externe. Vérifier que les partitions du SSD ne sont pas montées. Les commandes suivantes sont consultatives :

```bash
lsblk -o NAME,SIZE,MODEL,TRAN,PTTYPE,FSTYPE,LABEL,MOUNTPOINTS
sudo sgdisk --print /dev/sda
sudo sgdisk --verify /dev/sda
```

Avant l'intervention, des sauvegardes ciblées du MBR, de GPT, d'EFI et de la configuration GRUB avaient été réalisées sur une clé distincte ; sept empreintes SHA-256 avaient été vérifiées après reconnexion. La clé de sauvegarde a ensuite été retirée. Cette sauvegarde ciblée ne remplace pas une image complète du disque ni une sauvegarde des données personnelles.

## 4. Création de BIOS Boot (cas exact)
**Écriture sur la table GPT : ne pas exécuter si la plage n'est pas entièrement libre, si le numéro 3 est occupé, ou si le SSD n'est pas le bon.**

Simulation recommandée avant écriture :

```bash
sudo sgdisk --pretend --set-alignment=1 \
  --new=3:34:2047 --typecode=3:EF02 \
  --change-name=3:BIOS-Boot /dev/sda
```

Après validation de la simulation et des sauvegardes, commande exécutée avec succès :

```bash
sudo sgdisk --set-alignment=1 \
  --new=3:34:2047 --typecode=3:EF02 \
  --change-name=3:BIOS-Boot /dev/sda
sudo sgdisk --print /dev/sda
sudo sgdisk --verify /dev/sda
```

Résultat : `The operation has completed successfully.` puis `No problems found.` Les limites des partitions 1 et 2 sont inchangées. Les avertissements d'alignement concernent la fin de sda2 et le début de sda3 ; ils ont été acceptés dans ce cas particulier, sans déplacement de données. Il reste 2040 secteurs libres. Ne pas formater sda3.

## 5. Installation de GRUB BIOS depuis le Live
Monter le système installé (ici, aucun /boot séparé) :

```bash
sudo mount /dev/sda2 /mnt
findmnt /mnt
ls -la /mnt/boot/grub /mnt/usr/lib/grub
for d in dev sys proc run; do
  sudo mount --rbind /$d /mnt/$d
  sudo mount --make-rslave /mnt/$d
done
sudo chroot /mnt /bin/bash
```

Vérifier dans le chroot :

```bash
grub-install --version
ls -lh /usr/lib/grub/i386-pc/{modinfo.sh,boot.img,kernel.img,normal.mod,part_gpt.mod,ext2.mod}
dpkg -l | grep -E 'grub|shim'
grub-probe --target=device /boot/grub
```

Dans ce cas, grub-pc, grub-pc-bin et grub2-common étaient déjà installés, ainsi que les composants EFI. La sonde GRUB retourne `/dev/sda2`. Si les modules BIOS manquent, il faut résoudre ce préalable avant de poursuivre ; aucune installation de paquet supplémentaire n'a été nécessaire ici.

```bash
grub-install --target=i386-pc --recheck /dev/sda
ls -lh /boot/grub/i386-pc/{boot.img,core.img,normal.mod,part_gpt.mod,ext2.mod}
update-grub
grub-script-check /boot/grub/grub.cfg
```

La cible est le disque entier, pas sda3. Ne pas employer `--force` en cas d'erreur. Résultat observé : `Installation finished. No error reported.` L'image core.img faisait 28 Kio. La partition EFI n'a pas été montée ni modifiée directement pendant cette installation.

Contrôles supplémentaires en lecture seule :

```bash
dd if=/dev/sda bs=512 count=1 status=none | hexdump -C
dd if=/dev/sda3 bs=512 count=2 status=none | hexdump -C
sgdisk --verify /dev/sda
```

Le MBR contient la chaîne GRUB, la signature 55 aa et une référence au secteur 34 ; la partition BIOS Boot contient du code. Ces indices ne prouvent pas à eux seuls que le firmware exécutera ce code.

## 6. Premier démarrage autonome
Quitter le chroot et démonter proprement :

```bash
exit
sudo sync
sudo umount -R /mnt/run
sudo umount -R /mnt/proc
sudo umount -R /mnt/sys
sudo umount -R /mnt/dev
sudo umount /mnt
lsblk -o NAME,SIZE,FSTYPE,LABEL,MOUNTPOINTS
sudo poweroff
```

En cas d'erreur de démontage, s'arrêter et diagnostiquer ; ne pas forcer. Retirer la clé Live après arrêt ou à l'invite prévue. Au rallumage, F9 → Sources de démarrage héritées → disque Crucial CT480BX500SSD1. GRUB, l'écran de connexion puis le bureau Cinnamon sont apparus. Un second démarrage à froid sans F9 a également réussi, sans modification de l'ordre permanent du BIOS.

```bash
[ -d /sys/firmware/efi ] && echo UEFI || echo BIOS-Legacy
findmnt /
systemctl is-system-running
systemctl --failed
```

Résultats : BIOS Legacy et racine `/dev/sda2`, ext4, lecture/écriture.

## 7. Finitions et pérennité
### Service Casper
Le seul service en échec était `casper-md5check.service` : il cherchait `/cdrom/md5sum.txt`, absent du système installé. Après confirmation avec `systemctl status` et `journalctl -b -u casper-md5check.service`, les commandes suivantes ont résolu l'anomalie :

```bash
sudo systemctl disable --now casper-md5check.service
sudo systemctl reset-failed casper-md5check.service
systemctl is-system-running
systemctl --failed
```

Résultat : `running`, zéro unité en échec. Ne pas désactiver les vérifications normales de systèmes de fichiers.

### Paramètres GRUB
Sauvegarder `/etc/default/grub`, `/etc/default/grub.d` et `/boot/grub/grub.cfg` avant modification. Valeurs retenues dans `/etc/default/grub` :

```ini
GRUB_DEFAULT=0
GRUB_TIMEOUT_STYLE=menu
GRUB_TIMEOUT=5
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash"
GRUB_CMDLINE_LINUX=""
# GRUB_TERMINAL_OUTPUT=console
```

Conserver le distributeur d'origine et le fichier `50_linuxmint.cfg`. Le fichier local `99_local.cfg` (anciennement `99_diagnostic.cfg`) contient `GRUB_DISABLE_OS_PROBER=true`, choix adapté à ce système sans autre OS à détecter. La temporisation de sécurité recordfail de 30 secondes est conservée.

```bash
sudo update-grub
sudo grub-script-check /boot/grub/grub.cfg
sudo /usr/share/ubuntu-system-adjustments/systemd/adjust-grub-title
sudo grub-script-check /boot/grub/grub.cfg
sudo grub-editenv /boot/grub/grubenv list
```

Le script Mint, présent sur cette version, rétablit le titre Linux Mint 22.3 Cinnamon, la classe linuxmint et retire `$vt_handoff`. Ne pas relancer update-grub immédiatement après la personnalisation ; le titre Ubuntu peut réapparaître lors d'une régénération, sans constituer une panne. Le service ubuntu-system-adjustments était activé. Le mode graphique et les cinq secondes ont été testés avec succès.

### Cible permanente du paquet grub-pc
La cible debconf était vide malgré l'installation manuelle réussie. Identifier le lien du disque entier (sans suffixe -partN) :

```bash
ls -l /dev/disk/by-id/ | grep CT480BX500SSD1
```

Exemple à adapter impérativement, identifiant individuel anonymisé :

```bash
DISK_ID='/dev/disk/by-id/ata-IDENTIFIANT_A_REMPLACER'
readlink -f "$DISK_ID"
# Seulement après confirmation de la cible :
printf 'grub-pc grub-pc/install_devices multiselect %s\n' "$DISK_ID" | sudo debconf-set-selections
sudo debconf-show grub-pc
sudo dpkg --audit
sudo apt-get check
```

Le paramètre install_devices_failed_upgrade=true a été laissé intact : le script postinst montre qu'il sert de réponse debconf dans un cas de migration depuis l'ancien GRUB Legacy, distinct du mode BIOS Legacy. Aucune anomalie dpkg ou APT n'a été détectée. Aucune réinstallation supplémentaire n'a été effectuée.

## 8. Sauvegarde externe après réparation
Sur un support externe monté, créer un nouveau dossier distinct des sauvegardes initiales, s'y placer et vérifier `pwd` et `findmnt -T .` avant les commandes. Dans le cas étudié, une clé de 4 Go a suffi. Les commandes lisent le SSD et écrivent des fichiers sur la clé, jamais l'inverse.

```bash
sudo dd if=/dev/sda of=MBR_sda.bin bs=512 count=1 status=progress
sudo sgdisk --backup=GPT_sda.bin /dev/sda
sudo dd if=/dev/sda3 of=BIOS-Boot_sda3.img bs=512 status=progress
sudo dd if=/dev/sda1 of=EFI_sda1.img bs=4M status=progress
sudo sgdisk --print /dev/sda > Partitionnement_GPT.txt
sudo tar -czf Configuration_GRUB.tar.gz -C / etc/default/grub etc/default/grub.d etc/grub.d
sudo tar -czf Boot_GRUB.tar.gz -C / boot/grub
sudo tar -czf EFI_Fichiers.tar.gz -C /boot/efi .
cp /etc/fstab fstab.txt
sudo debconf-show grub-pc > GRUB_Debconf.txt
sudo blkid /dev/sda1 /dev/sda2 /dev/sda3 > UUID_Partitions.txt
ls -l /dev/disk/by-id/ | grep CT480BX500SSD1 > Identification_SSD.txt
```

Vérifier que /boot/efi correspond réellement à la partition EFI avant d'archiver. L'image EFI a été faite montée ; aucune cohérence hors ligne n'a été démontrée. Pour une nouvelle image, préférer une session Live avec la partition démontée. Les archives et fichiers privés ne doivent pas être publiés.

```bash
gzip -t Configuration_GRUB.tar.gz Boot_GRUB.tar.gz EFI_Fichiers.tar.gz
sha256sum -- MBR_sda.bin GPT_sda.bin BIOS-Boot_sda3.img \
 EFI_sda1.img Boot_GRUB.tar.gz Configuration_GRUB.tar.gz \
 EFI_Fichiers.tar.gz fstab.txt GRUB_Debconf.txt \
 Identification_SSD.txt Partitionnement_GPT.txt UUID_Partitions.txt > SHA256SUMS.txt
sha256sum -c SHA256SUMS.txt
sync
cd ~
```

Démonter et éjecter le support externe (vérifier son nom courant avec lsblk), le reconnecter et refaire `sha256sum -c SHA256SUMS.txt` depuis le dossier. Les douze contrôles ont réussi après reconnexion. Volume total : environ 521 Mio. Ce contrôle confirme l'intégrité des copies, pas la réussite d'une restauration.

## 9. Mises à jour et Timeshift (11 décembre)
Timeshift 25.12.4 : RSYNC, destination ext4 système, planification désactivée temporairement, dossiers personnels exclus. L'interface GTK s'est arrêtée avec une erreur de segmentation pendant l'estimation. La configuration avait été enregistrée ; la CLI a permis de créer les instantanés :

```bash
sudo timeshift --create --comments "Avant mises a jour"
sudo timeshift --list
```

Premier instantané : 10:27:41, 96 s, 7,6 Gio. Puis 227 mises à jour générales, le noyau 7.0 étant temporairement décoché dans le gestionnaire. Après contrôles dpkg/APT, initramfs et GRUB, redémarrage réussi avec 6.14. Ensuite installation du noyau 7.0.0-44, contrôle de la présence des deux noyaux et de leurs initramfs, validation de GRUB, redémarrage réussi. Le gestionnaire indiquait zéro mise à jour restante.

```bash
uname -r
systemctl is-system-running
systemctl --failed
findmnt /
sudo timeshift --create --comments "Apres mises a jour - noyau 7.0 valide"
sudo timeshift --list
```

Deuxième instantané : 11:03:11, 126 s, liens physiques depuis le premier ; total 12 Gio, 395 Gio disponibles selon df. État final : noyau 7.0.0-44-generic, BIOS Legacy, systemd running, aucune unité en échec. Ancien noyau 6.14 conservé. Le diagnostic GTK reste ouvert. Les instantanés locaux ne protègent pas d'une panne du SSD et excluent les données personnelles.

## 10. Stratégie de récupération (non testée intégralement)
- Si le nouveau noyau échoue mais GRUB fonctionne : options avancées → ancien noyau 6.14.0-37-generic, mode normal. Ne pas supprimer ce noyau avant validation de la stabilité.
- Si une mise à jour logicielle rend le système inutilisable : envisager la restauration Timeshift depuis le système ou une session Live compatible ; vérifier le point choisi et les options de restauration avant confirmation.
- Si GRUB ne démarre plus : démarrer en Live, identifier les partitions et vérifier GPT. Si les partitions sont intactes, privilégier la réinstallation GRUB BIOS par le chroot décrit plus haut, plutôt qu'une restauration brute.
- Si la GPT ou le SSD est endommagé : ne pas écrire à l'aveugle. Faire une image de secours et établir un diagnostic. Les sauvegardes MBR/GPT/BIOS Boot sont spécifiques à ce disque et à cette géométrie ; ne pas les restaurer sur un autre disque ou un partitionnement modifié sans expertise. Aucune restauration brute n'a été testée dans ce cas.

À faire ultérieurement : actualiser la sauvegarde externe GRUB après les mises à jour, dupliquer les sauvegardes sur un autre support, définir une planification Timeshift et sauvegarder séparément les données personnelles.

## Références et diffusion
- GNU GRUB, installation BIOS : https://www.gnu.org/software/grub/manual/grub/html_node/BIOS-installation.html
- Guide utilisateur Linux Mint : https://linuxmint-user-guide.readthedocs.io/en/latest/
- Forum officiel Linux Mint, section francophone : https://forums.linuxmint.com/viewforum.php?f=63
- Documentation locale : `man sgdisk`, `man grub-install`, `timeshift --help`.

Source primaire : résultats de commandes et observations de l'intervention des 10 et 11 décembre 2026, avec synthèse des échanges et investigations de novembre 2026. Identifiants individuels du matériel, nom utilisateur système et chemins personnels retirés. Documentation technique originale sous licence [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.fr). Les portraits sont exclus de cette licence, y compris dans les PDF et Markdown ; leur réutilisation est soumise aux droits et autorisations applicables.

## Signatures

| Stephan | Camille |
| :---: | :---: |
| <img src="../portraits/stephan.png" width="150" alt="Portrait de Stephan"> | <img src="../portraits/camille.png" width="150" alt="Portrait illustratif généré par IA de Camille"> |
| **Stephan** | **Camille** |
| Développeur applicatif web / Développeur Symfony | Assistante IA ChatGPT |
| Propriétaire de la station de travail HP Z420 ; réalisation des interventions, collecte des résultats et validation sur le matériel. | Partenaire de diagnostic, de recherche de solutions, de préparation des interventions et de rédaction technique. |

*Portrait de Stephan validé pour cette édition ; portrait de Camille illustratif, généré par IA.*

Ce retour d’expérience est le fruit de notre collaboration et de notre décision commune de donner une seconde vie à cette station de travail.
