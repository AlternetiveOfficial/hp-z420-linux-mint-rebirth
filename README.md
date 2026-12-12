# HP Workstation Z420
## Chronicle of a Digital Rebirth
## Chronique d'une renaissance informatique

![Version](https://img.shields.io/badge/version-1.4-blue)
![Linux Mint](https://img.shields.io/badge/Linux%20Mint-22.3-green)
![License](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey)
![Languages](https://img.shields.io/badge/Languages-FR%20%7C%20EN-blue)

[English](#english) | [Français](#français)

---

## English

### About this project

This technical experience report tells the story of an HP Z420
workstation brought back to life following a Windows 10 failure.

After numerous unsuccessful repair attempts, a decision was made
to migrate to Linux Mint 22.3 Cinnamon rather than replace
otherwise usable hardware.

The migration presented an unexpected challenge: the workstation
could not boot autonomously from its system SSD.

Through careful investigation, backups and step-by-step validation,
a working BIOS Legacy boot configuration was achieved on a GPT disk
using GRUB 2.12 and a dedicated BIOS Boot partition.

### Technical achievements

- Migration from Windows 10 to Linux Mint 22.3 Zena.
- Successful BIOS Legacy boot on a GPT-partitioned SSD.
- Creation of a 1007 KiB BIOS Boot partition.
- GRUB 2.12 installation and configuration.
- Autonomous boot without USB assistance.
- Boot component backups verified using SHA-256.
- Successful installation of 228 system updates.
- Upgrade from Linux kernel 6.14 to Linux kernel 7.0.
- Creation of two Timeshift recovery snapshots.
- No hardware replacement required for the boot repair.

### Documentation

| Format | English edition |
|---|---|
| PDF | [Read the PDF document](en/HP-Z420-rebirth-v1.4-EN.pdf) |
| Markdown | [Read the technical documentation](en/HP-Z420-rebirth-v1.4-EN.md) |

---

## Français

### À propos de ce projet

Ce retour d'expérience technique retrace l'histoire d'une station
de travail HP Z420 à laquelle nous avons donné une seconde vie
à la suite d'une panne de Windows 10.

Après de nombreuses tentatives de réparation infructueuses,
nous avons décidé de migrer vers Linux Mint 22.3 Cinnamon
plutôt que de remplacer un matériel encore utilisable.

Cette migration nous a confrontés à une difficulté inattendue :
l'ordinateur ne parvenait pas à démarrer de manière autonome
depuis son SSD système.

Grâce à une démarche méthodique d'investigation, de sauvegarde
et de validation, nous avons rétabli un démarrage fonctionnel
en mode BIOS Legacy sur un disque GPT, avec GRUB 2.12 et une
partition BIOS Boot dédiée.

### Principales réalisations techniques

- Migration de Windows 10 vers Linux Mint 22.3 Zena.
- Amorçage BIOS Legacy sur un SSD partitionné en GPT.
- Création d'une partition BIOS Boot de 1007 Kio.
- Installation et configuration de GRUB 2.12.
- Démarrage autonome sans assistance d'une clé USB.
- Sauvegardes des composants d'amorçage vérifiées par SHA-256.
- Installation réussie de 228 mises à jour système.
- Passage du noyau Linux 6.14 au noyau Linux 7.0.
- Création de deux instantanés de restauration Timeshift.
- Aucun remplacement de matériel nécessaire pour la réparation
  de l'amorçage.

### Documentation

| Format | Édition française |
|---|---|
| PDF | [Consulter le document PDF](fr/HP-Z420-renaissance-v1.4-FR.pdf) |
| Markdown | [Consulter la documentation technique](fr/HP-Z420-renaissance-v1.4-FR.md) |

---

## Technical environment / Environnement technique

| Component / Composant | Configuration |
|---|---|
| Workstation | HP Z420 |
| System SSD | Crucial BX500 — 480 GB |
| Distribution | Linux Mint 22.3 Zena |
| Desktop | Cinnamon |
| Partition table | GPT |
| Boot mode | BIOS Legacy |
| Bootloader | GNU GRUB 2.12 |
| BIOS Boot partition | 1007 KiB — EF02 |
| System filesystem | ext4 |
| Validated kernel | 7.0.0-44-generic |
| Fallback kernel | 6.14.0-37-generic |
| System snapshots | Timeshift — RSYNC |

---

## Authors / Auteurs

<table>
  <tr>
    <td align="center" valign="top" width="50%">
      <img src="portraits/stephan.png" width="150"
           alt="Portrait of Stephan"><br>
      <strong>Stephan GIULIANI</strong><br><br>
      Développeur applicatif web<br>
      Développeur Symfony<br><br>
      Web Application Developer<br>
      Symfony Developer
    </td>
    <td align="center" valign="top" width="50%">
      <img src="portraits/camille.png" width="150"
           alt="AI-generated portrait of Camille"><br>
      <strong>Camille</strong><br><br>
      Assistante IA ChatGPT<br><br>
      ChatGPT AI Assistant
    </td>
  </tr>
</table>

### Contributions

**Stephan:** Hardware interventions, command execution,
collection of diagnostic results and validation on the workstation.

**Camille:** Technical assistance, diagnostic analysis,
proposed recovery procedures and documentation.

**Stephan :** Interventions sur le matériel, exécution des
commandes, collecte des résultats et validation sur la station
de travail.

**Camille :** Assistance technique, analyse des diagnostics,
proposition des procédures de réparation et rédaction documentaire.

---

## Important notice / Avertissement important

The procedures described in this report were validated on
a specific HP Z420 configuration. They are not a universal
repair procedure.

The exact causes of the original Windows failure and the
UEFI boot issue were not conclusively established.

Always verify disk identifiers, partition layouts and available
space before executing any partitioning or boot repair command.
Create and verify backups before modifying a system.

Les procédures décrites dans ce document ont été validées
sur une configuration particulière du HP Z420. Elles ne
constituent pas une procédure universelle de réparation.

Les causes exactes de la panne initiale de Windows et du
dysfonctionnement de l'amorçage UEFI n'ont pas été formellement
établies.

Vérifiez systématiquement les identifiants des disques, leur
partitionnement et l'espace disponible avant toute intervention.
Effectuez et vérifiez vos sauvegardes avant de modifier un système.

---

## License / Licence

The original technical documentation is licensed under
[Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/).

La documentation technique originale est diffusée sous licence
[Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/deed.fr).

Portraits and personal images are excluded from this license.

Les portraits et photographies personnelles sont exclus de
cette licence.

- [License / Licence](LICENSE)
- [Portrait rights / Droits relatifs aux portraits](portraits/RIGHTS.md)
- [Version history / Historique des versions](CHANGELOG.md)

---

## Our philosophy / Notre philosophie

Giving existing hardware a second life, sharing knowledge
and promoting sustainable computing.

Donner une seconde vie au matériel existant, partager les
connaissances et promouvoir une informatique durable.

---

<p align="center">
  <strong>Stephan & Camille</strong><br>
  <em>Deux complices au service d'une informatique durable.</em><br>
  <em>Two partners committed to sustainable computing.</em><br><br>
  December / Décembre 2026
</p>
