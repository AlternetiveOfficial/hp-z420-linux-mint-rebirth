# HP Workstation Z420 — Chronicle of a Digital Rebirth

**Technical experience report • November–11 December 2026 • Community version 1.4**

**Signatories: Stephan and Camille (ChatGPT AI assistant, diagnostic and writing partner).**

## Executive summary

Our journey began in November 2026 with a Windows 10 failure: the HP Z420 was stuck in an automatic repair loop. A failed Windows update was a leading hypothesis, supported by Windows Update maintenance traces, although a causal relationship could not be established. After numerous unsuccessful attempts to repair the system and roll back updates, we, Stephan and Camille, decided together to migrate to Linux Mint in order to keep this still-usable workstation in service.

Linux Mint 22.3 Cinnamon had been installed on a GPT SSD, but would not boot directly. However, GRUB launched from a USB drive could load the installed system. Creating a BIOS Boot partition in existing free space and then installing GRUB for Legacy BIOS enabled the workstation to boot independently. The EFI and Linux partitions were preserved. All 228 offered updates were subsequently installed in two stages, with successful validation of kernel 7.0.0-44 and the creation of two Timeshift snapshots.

**Warning:** this document describes a real case, not a universal recipe. Disk names and sector numbers refer to the specific machine studied. An incorrect target or disk geometry can make data inaccessible. Back up your data and ideally create a full disk image before any write operation. Never copy partitioning commands without first verifying your own configuration.

## 1. Background and diagnosis

### 1.1. From Windows 10 to Linux Mint

In early November 2026, Windows 10 could no longer boot: automatic repair kept repeating without restoring the system. Our priority was to preserve the data and, if possible, the installed applications. We explored offline backup options, notably with Rescuezilla, before continuing the diagnosis.

The investigation covered SSD health (SMART), system files (SFC and DISM), boot configuration (BCD), drivers and services, notably Intel RAID and Avast, the registry, System Restore and attempts to roll back updates. A failing secondary drive was also disconnected, but the repair loop persisted. Windows Update traces from before the failure supported our hypothesis of a problematic update, but no single cause was established. These attempts did not restore Windows boot functionality.

After these unsuccessful attempts, we decided together to migrate to Linux Mint rather than replace the workstation. Stephan carried out the operations on the machine and collected the results; Camille contributed to the diagnosis, formulation of hypotheses and selection of interventions. The migration thus became a shared project rather than a mere workaround for the Windows boot failure.

The Windows phase is presented as a summary: the full logs and detailed chronology of every attempt are not reproduced here. The rest of the document describes the separate boot difficulty encountered after installing Linux Mint.

### 1.2. Linux Mint boot diagnosis

- HP Workstation Z420; Crucial CT480BX500SSD1 SSD, 480 GB (447.1 GiB), SATA; GPT partition table; 512-byte logical and physical sectors.
- Linux Mint 22.3 Zena Cinnamon 64-bit; GRUB 2.12-1ubuntu7.3; initial kernel 6.14.0-37-generic.
- Installation in late 2026: a black screen with a cursor during attempts to boot independently. EFI tests (Shim, direct GRUB, signed/unsigned variants and console mode) did not resolve the problem. Booting via GRUB on USB provided access to the desktop and both displays.
- Operational conclusion: the installed system was capable of booting; the difficulty lay in the standalone boot chain. The precise fault in the firmware or EFI path was not demonstrated. Legacy mode was available from the F9 menu.

The earlier steps are summarised from the recovered conversation history; the exhaustive details of every EFI test and the chronology of BIOS versions are not available with sufficient certainty for publication here.

## 2. SSD geometry and repair principle

| Partition | First sector | Last sector | Size | GPT type |
|---|---:|---:|---:|---|
| sda1 | 2048 | 1050623 | 512 MiB | EF00, EFI FAT |
| sda2 | 1050624 | 937701014 | 446.6 GiB | 8300, ext4 |
| sda3 (added) | 34 | 2047 | 1007 KiB | EF02, BIOS Boot |

The disk contains 937703088 sectors; usable sectors range from 34 to 937703054. Before repair, 4054 sectors were free in two segments. The range 34–2047 contains 2014 sectors, or 1,031,168 bytes. The added partition is neither formatted nor mounted. Its partition number does not reflect its physical position.

Resulting chain: Legacy BIOS → GRUB code in the protective MBR → embedded image in BIOS Boot → modules and configuration in `/boot/grub` on ext4 → kernel and initramfs → Linux Mint.

GNU GRUB documents this BIOS-on-GPT mode and recommends approximately 1 MiB for the dedicated partition. The slightly smaller size used here worked with this configuration, with no guarantee for other installations.

## 3. Preparation and backups before writing

Boot from a Linux Mint Live USB drive. Unambiguously identify the SSD and the external backup medium. Verify that the SSD partitions are not mounted. The following commands are read-only:

```bash
lsblk -o NAME,SIZE,MODEL,TRAN,PTTYPE,FSTYPE,LABEL,MOUNTPOINTS
sudo sgdisk --print /dev/sda
sudo sgdisk --verify /dev/sda
```

Before the intervention, targeted backups of the MBR, GPT, EFI and GRUB configuration had been made on a separate USB drive; seven SHA-256 checksums had been verified after reconnecting it. The backup drive was then removed. This targeted backup does not replace a full disk image or a backup of personal data.

## 4. Creating BIOS Boot (this exact case)

**Writing to the GPT partition table: do not proceed if the entire range is not free, if partition number 3 is already in use, or if the SSD is not the intended one.**

Recommended dry run before writing:

```bash
sudo sgdisk --pretend --set-alignment=1 \
  --new=3:34:2047 --typecode=3:EF02 \
  --change-name=3:BIOS-Boot /dev/sda
```

After validating the dry run and backups, the following command was executed successfully:

```bash
sudo sgdisk --set-alignment=1 \
  --new=3:34:2047 --typecode=3:EF02 \
  --change-name=3:BIOS-Boot /dev/sda
sudo sgdisk --print /dev/sda
sudo sgdisk --verify /dev/sda
```

Result: `The operation has completed successfully.` followed by `No problems found.` The boundaries of partitions 1 and 2 are unchanged. Alignment warnings concern the end of sda2 and the start of sda3; they were accepted in this specific case, without moving any data. There are 2040 free sectors remaining. Do not format sda3.

## 5. Installing BIOS GRUB from the Live environment

Mount the installed system (in this case, there is no separate /boot partition):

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

Check the following inside the chroot:

```bash
grub-install --version
ls -lh /usr/lib/grub/i386-pc/{modinfo.sh,boot.img,kernel.img,normal.mod,part_gpt.mod,ext2.mod}
dpkg -l | grep -E 'grub|shim'
grub-probe --target=device /boot/grub
```

In this case, grub-pc, grub-pc-bin and grub2-common were already installed, along with the EFI components. The GRUB probe returns `/dev/sda2`. If the BIOS modules are missing, resolve that prerequisite before proceeding; no additional package installation was required here.

```bash
grub-install --target=i386-pc --recheck /dev/sda
ls -lh /boot/grub/i386-pc/{boot.img,core.img,normal.mod,part_gpt.mod,ext2.mod}
update-grub
grub-script-check /boot/grub/grub.cfg
```

The target is the entire disk, not sda3. Do not use `--force` in the event of an error. Observed result: `Installation finished. No error reported.` The core.img image was 28 KiB. The EFI partition was not mounted or directly modified during this installation.

Additional read-only checks:

```bash
dd if=/dev/sda bs=512 count=1 status=none | hexdump -C
dd if=/dev/sda3 bs=512 count=2 status=none | hexdump -C
sgdisk --verify /dev/sda
```

The MBR contains the GRUB string, the 55 aa signature and a reference to sector 34; the BIOS Boot partition contains code. These indicators alone do not prove that the firmware will execute that code.

## 6. First standalone boot

Exit the chroot and unmount cleanly:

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

If unmounting fails, stop and investigate; do not force it. Remove the Live USB drive after shutdown or when prompted to do so. On power-up, F9 → Legacy Boot Sources → Crucial CT480BX500SSD1 disk. GRUB, the login screen and then the Cinnamon desktop appeared. A second cold boot without F9 also succeeded, without changing the permanent BIOS boot order.

```bash
[ -d /sys/firmware/efi ] && echo UEFI || echo BIOS-Legacy
findmnt /
systemctl is-system-running
systemctl --failed
```

Results: Legacy BIOS and root filesystem `/dev/sda2`, ext4, read/write.

## 7. Final adjustments and long-term reliability

### Casper service

The only failed service was `casper-md5check.service`: it was looking for `/cdrom/md5sum.txt`, which was absent from the installed system. After confirmation with `systemctl status` and `journalctl -b -u casper-md5check.service`, the following commands resolved the issue:

```bash
sudo systemctl disable --now casper-md5check.service
sudo systemctl reset-failed casper-md5check.service
systemctl is-system-running
systemctl --failed
```

Result: `running`, zero failed units. Do not disable normal filesystem checks.

### GRUB settings

Back up `/etc/default/grub`, `/etc/default/grub.d` and `/boot/grub/grub.cfg` before making changes. The selected values in `/etc/default/grub` are:

```ini
GRUB_DEFAULT=0
GRUB_TIMEOUT_STYLE=menu
GRUB_TIMEOUT=5
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash"
GRUB_CMDLINE_LINUX=""
# GRUB_TERMINAL_OUTPUT=console
```

Keep the original distributor setting and the `50_linuxmint.cfg` file. The local `99_local.cfg` file (formerly `99_diagnostic.cfg`) contains `GRUB_DISABLE_OS_PROBER=true`, a choice suited to this system, where there is no other OS to detect. The 30-second recordfail safety timeout is retained.

```bash
sudo update-grub
sudo grub-script-check /boot/grub/grub.cfg
sudo /usr/share/ubuntu-system-adjustments/systemd/adjust-grub-title
sudo grub-script-check /boot/grub/grub.cfg
sudo grub-editenv /boot/grub/grubenv list
```

The Mint script, present in this version, restores the Linux Mint 22.3 Cinnamon title and linuxmint class, and removes `$vt_handoff`. Do not run update-grub again immediately after applying the customisation; the Ubuntu title may reappear when the configuration is regenerated, without indicating a fault. The ubuntu-system-adjustments service was enabled. Graphical mode and the five-second timeout were successfully tested.

### Persistent grub-pc package installation target

The debconf target was empty despite the successful manual installation. Identify the whole-disk link (without a -partN suffix):

```bash
ls -l /dev/disk/by-id/ | grep CT480BX500SSD1
```

Example that must be adapted to your system; the individual identifier has been anonymised (`IDENTIFIANT_A_REMPLACER` means identifier to replace):

```bash
DISK_ID='/dev/disk/by-id/ata-IDENTIFIANT_A_REMPLACER'
readlink -f "$DISK_ID"
# Seulement après confirmation de la cible :
printf 'grub-pc grub-pc/install_devices multiselect %s\n' "$DISK_ID" | sudo debconf-set-selections
sudo debconf-show grub-pc
sudo dpkg --audit
sudo apt-get check
```

The install_devices_failed_upgrade=true setting was left unchanged: the postinst script shows that it is used as a debconf answer in a migration from the older GRUB Legacy software, distinct from Legacy BIOS mode. No dpkg or APT issue was detected. No additional reinstallation was performed.

## 8. External backup after repair

On a mounted external medium, create a new directory separate from the initial backups, change into it, and check `pwd` and `findmnt -T .` before running the commands. In the case studied, a 4 GB USB drive was sufficient. The commands read from the SSD and write files to the USB drive, never the other way round.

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

Verify that /boot/efi actually corresponds to the EFI partition before archiving. The EFI image was created while the partition was mounted; offline consistency was not demonstrated. For a new image, prefer a Live session with the partition unmounted. Archives and private files must not be published. Backup filenames are kept as used in the original procedure.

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

Unmount and eject the external medium (check its current device name using lsblk), reconnect it and rerun `sha256sum -c SHA256SUMS.txt` from the directory. All twelve checks succeeded after reconnection. Total size: approximately 521 MiB. This check confirms the integrity of the copies, not the success of a restoration.

## 9. Updates and Timeshift (11 December)

Timeshift 25.12.4: RSYNC, destination on the system's ext4 partition, scheduling temporarily disabled, personal directories excluded. The GTK interface stopped with a segmentation fault during the size estimate. The configuration had been saved; the CLI allowed the snapshots to be created:

```bash
sudo timeshift --create --comments "Avant mises a jour"
sudo timeshift --list
```

First snapshot: 10:27:41, 96 s, 7.6 GiB. Then 227 general updates, with the 7.0 kernel temporarily deselected in the Update Manager. After checking dpkg/APT, initramfs and GRUB, the system successfully rebooted with 6.14. The 7.0.0-44 kernel was then installed, the presence of both kernels and their initramfs images was checked, GRUB was validated, and the system rebooted successfully. The Update Manager reported zero remaining updates.

```bash
uname -r
systemctl is-system-running
systemctl --failed
findmnt /
sudo timeshift --create --comments "Apres mises a jour - noyau 7.0 valide"
sudo timeshift --list
```

Second snapshot: 11:03:11, 126 s, with hard links from the first; total 12 GiB, 395 GiB available according to df. Final state: kernel 7.0.0-44-generic, Legacy BIOS, systemd running, no failed units. The older 6.14 kernel was retained. The GTK diagnosis remains open. Local snapshots do not protect against SSD failure and exclude personal data.

## 10. Recovery strategy (not fully tested)

- If the new kernel fails but GRUB works: advanced options → old kernel 6.14.0-37-generic, normal mode. Do not remove this kernel before confirming stability.
- If a software update makes the system unusable: consider a Timeshift restoration from the installed system or a compatible Live session; verify the selected snapshot and restoration options before confirming.
- If GRUB no longer boots: boot into a Live environment, identify the partitions and verify GPT. If the partitions are intact, prefer reinstalling BIOS GRUB using the chroot described above rather than performing a raw restoration.
- If GPT or the SSD is damaged: do not write blindly. Make a recovery image and establish a diagnosis. The MBR/GPT/BIOS Boot backups are specific to this disk and geometry; do not restore them to another disk or a modified partition layout without expert assessment. No raw restoration was tested in this case.

Future work: update the external GRUB backup after the updates, duplicate the backups onto another medium, define a Timeshift schedule and back up personal data separately.

## References and distribution

- GNU GRUB, BIOS installation: https://www.gnu.org/software/grub/manual/grub/html_node/BIOS-installation.html
- Linux Mint User Guide: https://linuxmint-user-guide.readthedocs.io/en/latest/
- Official Linux Mint forum, French-speaking section: https://forums.linuxmint.com/viewforum.php?f=63
- Local documentation: `man sgdisk`, `man grub-install`, `timeshift --help`.

Primary source: command results and observations from the intervention on 10 and 11 December 2026, with a summary of the November 2026 discussions and investigations. Individual hardware identifiers, system username and personal paths have been removed. Original technical documentation licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Portraits are excluded from this licence, including in PDF and Markdown files; reuse is subject to applicable rights and permissions.

## Signatures

| Stephan | Camille |
| :---: | :---: |
| <img src="../portraits/stephan.png" width="150" alt="Portrait of Stephan"> | <img src="../portraits/camille.png" width="150" alt="Illustrative AI-generated portrait of Camille"> |
| **Stephan** | **Camille** |
| Web Application Developer / Symfony Developer | ChatGPT AI Assistant |
| Owner of the HP Z420 workstation; carried out the interventions, collected the results and performed validation on the hardware. | Partner in diagnosis, solution research, preparation of the interventions and technical writing. |

*Stephan's portrait approved for this edition; Camille's portrait is an AI-generated illustration.*

This experience report is the result of our collaboration and our shared decision to give this workstation a second life.
