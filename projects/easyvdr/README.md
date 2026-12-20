# EasyVDR & Digitainer / Installation guide for EasyVDR 0.6 on the Medion Digitainer

> **EN:** A step-by-step guide (in German, with photos) for installing EasyVDR 0.6 on a Medion Linspire MD 6202 "Digitainer" with a TechniSat SkyStar2 card and the TS35 remote control, optionally as a dual-boot system with Windows XP.
>
> **DE:** Eine Schritt-für-Schritt-Anleitung (auf Deutsch, mit Fotos) zur Installation von EasyVDR 0.6 auf einem Medion Linspire MD 6202 „Digitainer“ mit TechniSat-SkyStar2-Karte und der Fernbedienung TS35, wahlweise als Dual-Boot-System mit Windows XP.

## Release Information / Eckdaten

| | |
|---|---|
| **Project start / Projektbeginn** | ca. 2008-07 |
| **First release / Erste Veröffentlichung** | 2008-11 (guide dated 2008-11-16 / Anleitung datiert 2008-11-16; Forumsbeitrag: *zu ergänzen / to be added*) |
| **Latest version / Aktuelle Version** | Guide for EasyVDR 0.6 (2008-11-16) / Anleitung für EasyVDR 0.6 (2008-11-16) |
| **Platform / Plattform** | Medion Linspire MD 6202 "Digitainer" (Celeron 850, 512 MB RAM, 200 GB hard disk), TechniSat SkyStar2, TS35 remote |
| **Type / Art** | Guide / Anleitung |
| **Status** | Completed / Abgeschlossen |
| **Distribution / Verbreitung** | vdr-portal.de forum; PDF in this archive / PDF in diesem Archiv |
| **License / Lizenz** | Guide: freely usable / Anleitung: frei verwendbar |

---

## English

### Overview

EasyVDR is a Linux distribution on a Debian basis that turns a PC into a digital video recorder around the VDR software. This guide describes the installation of version 0.6 on a Medion Linspire MD 6202, which I called the "Digitainer", together with a TechniSat SkyStar2 card and the TS35 remote control with a serial infrared receiver. The PDF calls this a simple and inexpensive basic equipment for EasyVDR.

The guide has 32 steps, each with a photo. It is written for beginners in "EasyVDR + Linux" and also covers an optional dual-boot setup with Windows XP. It is written in German.

### Why it was made

I wanted to use the Digitainer as a VDR video recorder, and I got it running stably with EasyVDR 0.6. As a beginner myself, I had needed a lot of help from experienced users in the forum. The guide is my way of passing on what I had learned, so that other beginners with the same combination of hardware do not have to find out every step on their own.

The dual-boot option comes from my own use: besides recording, I wanted to be able to play an occasional PC game (GTA Vice City) and some old Amiga games with the Amiga emulator WinUAE under Windows XP on the same machine.

The guide is an original write-up of my own installation. It is not a rebuild of someone else's guide.

### Background

EasyVDR is a community distribution. Setting it up for the first time requires some Linux knowledge, for example for partitioning, editing configuration files and setting up the remote control. The guide takes beginners through these steps with photos and uses the file manager `mc` for most tasks, because not everybody is familiar with Linux.

### Project History

I installed EasyVDR 0.6 on the Digitainer in 2008. The system date on the photos in the guide is 10 July 2008, so I take July 2008 as the project start. I can no longer say the exact date. After I had the system running stably with the help of users in the vdr-portal.de forum, I wrote the guide. The PDF is dated 16 November 2008, and I published it in the forum.

The system then ran unchanged until about 2016, when we bought a Panasonic hard disk recorder and a new television.

### Technical Description

The setup consists of the following parts:

- **Computer:** Medion Linspire MD 6202 "Digitainer" with a Celeron 850 processor, 512 MB RAM and a 200 GB hard disk.
- **TV card:** TechniSat SkyStar2 (PCI).
- **Remote control:** TechniSat TS35 with a serial infrared receiver, connected via LIRC to the serial port `com1`.
- **Software:** easyVDR 0.600 on a Debian basis with VDR 1.4.7 and kernel 2.6.22.15 (according to the photos in the guide).

During the installation, the log shows that EasyVDR is configured for "Softdevice" operation and checks whether a full-featured (FF) card is present. The VDR menu of the system has a Softdevice entry.

**Partitioning for dual boot.** The installer is started in interactive mode, and the partitions are created with CFDSK. The Windows partition is `hda1` (NTFS, about 15 GB). I add three Linux partitions of type 83: `hda2` (about 1 GB), `hda3` (about 8 GB, marked as boot partition) and `hda4` (the rest of the disk, about 175 GB). I do without a swap partition. All three Linux partitions get the file system ext3. The installer recognises the other operating system and offers dual boot.

**Remote control.** The remote is set up by pointing two symbolic links to the TS35 files: `/etc/lircd.conf` to `/etc/vdr/remotes/Technisat-TS35/lircd.conf` and `/etc/vdr/remote.conf` to `/etc/vdr/remotes/Technisat-TS35/remote.conf`. In the second file, I add one line at the end: `softdevice-dfb.Up 0000000100010021`. In the VDR menu, the LIRC port is set to `com1`.

**Boot menu.** For dual boot, the GRUB file `/boot/grub/menu.lst` gets an additional entry for Windows XP.

**Sound.** `alsamixer` is used to turn all sound channels to maximum and unmute them. `alsactl store` saves the settings. Without this step, the sound output works but is rather quiet.

### Features

- Complete installation of EasyVDR 0.6 on one specific hardware combination
- Optional dual boot with Windows XP
- Setup of the TechniSat TS35 remote control with LIRC
- Maximum sound volume with `alsamixer`
- 32 steps, each with a photo

### Requirements

- Medion Linspire MD 6202 "Digitainer" (or a similar PC)
- TechniSat SkyStar2 card with the TS35 remote control and its serial infrared receiver
- A keyboard
- The EasyVDR 0.6 CD
- For dual boot: a Windows XP installation, and a tool to back up and restore the Windows partition (I used PowerQuest Drive Image)

### Installation and Usage

<details>
<summary>Summary of the installation steps / Zusammenfassung der Installationsschritte</summary>

1. **Preparation.** Remove the "Linspire" sticker, so that the device becomes a "Digitainer". Insert the EasyVDR 0.6 CD and boot from it.
2. **Dual boot only: install Windows first.** Install Windows XP before EasyVDR, and do not let the Windows installer partition the disk automatically. I use a partition of 15 GB. Then back up this partition (I used PowerQuest Drive Image and a `.PQI` image file). EasyVDR destroys the Windows partition during its installation, despite its apparent dual-boot support. The backup is restored later.
3. **Fully automatic installation (no dual boot).** Remove the CD when asked, and insert it again after the drive has been opened once more. Continue with step 5.
4. **Interactive installation (dual boot).** Leave the CD in the drive. Choose "interactive installation", then CFDSK, and create the partitions as described above. Confirm the dual-boot question, choose ext3 for all three Linux partitions, and confirm each following step with Enter. This takes a while.
5. **First start from hard disk.** The hardware is configured. Remove the CD when asked, otherwise the system boots from the CD again.
6. **Updates.** Available updates are installed automatically, then the system restarts.
7. **Reach the console.** At the next start, press Ctrl+C at about the message "mounte restliche Laufwerke". Log in as `root` and enter `stopvdr` at once, so that the console is not covered by the VDR software. Start `mc` with the command `mc`.
8. **Remote control.** In `mc`, edit the two symbolic links (menu "Datei", "Symlink bearbeiten") and add the line to `remote.conf` with F4, as described above.
9. **Dual boot only: boot menu.** Add an entry to `/boot/grub/menu.lst`:

   ```
   title WindowsXP
   rootnoverify (hd0,0)
   makeactive
   chainloader +1
   savedefault 0
   ```

10. **Sound.** Leave `mc`, run `alsamixer`, turn all channels to maximum, unmute them with the M key, and leave with Esc. Save with `alsactl store`. Then restart with `reboot`.
11. **Dual boot only: restore Windows.** Restore the backup of the Windows partition.
12. **First use.** If the remote does not react, open the menu "System", "Einstellungen", "Fernbedienung", "Lirc-Einstellungen" with the keyboard, and set "Lirc Comport" to `com1`. Then select a channel list.
13. **Dual boot only:** at system start, "WindowsXP" can be chosen in the boot menu.

</details>

### Known Limitations

- The guide was written for exactly this combination of hardware. The PDF itself states that it makes no claim to completeness or perfection.
- With dual boot, the installation of EasyVDR destroys the Windows partition, so the backup is essential.
- The guide is only available in German and describes only EasyVDR 0.6. It was not updated for later EasyVDR versions.

### Version History

| Version | Date | Notes |
|---------|------|-------|
| Guide for EasyVDR 0.6 | 2008-11-16 | PDF with 32 steps, German, published in the vdr-portal.de forum |

---

## Deutsch

### Übersicht

EasyVDR ist eine Linux-Distribution auf Debian-Basis, die einen PC mit der VDR-Software zu einem digitalen Videorekorder macht. Diese Anleitung beschreibt die Installation der Version 0.6 auf einem Medion Linspire MD 6202, den ich „Digitainer“ nannte, zusammen mit einer TechniSat-SkyStar2-Karte und der Fernbedienung TS35 mit seriellem Infrarot-Empfänger. Das PDF bezeichnet das als einfache und günstige Grundausstattung für EasyVDR.

Die Anleitung hat 32 Schritte, jeweils mit einem Foto. Sie richtet sich an Neueinsteiger in Sachen „EasyVDR + Linux“ und behandelt auch eine optionale Dual-Boot-Einrichtung mit Windows XP. Sie ist auf Deutsch geschrieben.

### Warum es entstand

Ich wollte den Digitainer als VDR-Videorekorder einsetzen, und ich habe ihn mit EasyVDR 0.6 stabil zum Laufen gebracht. Als Anfänger hatte ich selbst viel Hilfe von erfahrenen Nutzern im Forum gebraucht. Mit der Anleitung gebe ich weiter, was ich gelernt hatte, damit andere Neueinsteiger mit derselben Hardware-Kombination nicht jeden Schritt selbst herausfinden müssen.

Die Dual-Boot-Option stammt aus meiner eigenen Nutzung: Neben dem Aufnehmen wollte ich auf demselben Rechner gelegentlich ein PC-Spiel (GTA Vice City) und einige alte Amiga-Spiele mit dem Amiga-Emulator WinUAE unter Windows XP spielen.

Die Anleitung ist eine eigene Beschreibung meiner Installation. Sie ist kein Nachbau der Anleitung eines anderen.

### Hintergrund

EasyVDR ist eine Community-Distribution. Die erste Einrichtung erfordert einige Linux-Kenntnisse, zum Beispiel für das Partitionieren, das Bearbeiten von Konfigurationsdateien und das Einrichten der Fernbedienung. Die Anleitung führt Neueinsteiger mit Fotos durch diese Schritte und verwendet für die meisten Aufgaben den Dateimanager `mc`, weil sich nicht jeder mit Linux auskennt.

### Projektgeschichte

Ich habe EasyVDR 0.6 im Jahr 2008 auf dem Digitainer installiert. Das Systemdatum auf den Fotos der Anleitung ist der 10. Juli 2008, deshalb nehme ich Juli 2008 als Projektbeginn an. Das genaue Datum kann ich nicht mehr sagen. Nachdem ich das System mit der Hilfe von Nutzern im Forum vdr-portal.de stabil zum Laufen hatte, habe ich die Anleitung geschrieben. Das PDF ist auf den 16. November 2008 datiert, und ich habe es im Forum veröffentlicht.

Das System lief danach unverändert bis etwa 2016, als wir einen Panasonic-Festplattenrecorder und einen neuen Fernseher gekauft haben.

### Technische Beschreibung

Der Aufbau besteht aus diesen Teilen:

- **Rechner:** Medion Linspire MD 6202 „Digitainer“ mit Celeron-850-Prozessor, 512 MB RAM und 200-GB-Festplatte.
- **TV-Karte:** TechniSat SkyStar2 (PCI).
- **Fernbedienung:** TechniSat TS35 mit seriellem Infrarot-Empfänger, über LIRC am seriellen Anschluss `com1` betrieben.
- **Software:** easyVDR 0.600 auf Debian-Basis mit VDR 1.4.7 und Kernel 2.6.22.15 (laut den Fotos der Anleitung).

Bei der Installation zeigt das Protokoll, dass EasyVDR für den „Softdevice“-Betrieb eingerichtet wird und prüft, ob eine Karte mit Hardware-Decoder (FF-Karte) vorhanden ist. Das VDR-Menü des Systems hat einen Eintrag „Softdevice“.

**Partitionierung für Dual-Boot.** Das Installationsprogramm wird im interaktiven Modus gestartet, die Partitionen werden mit CFDSK angelegt. Die Windows-Partition ist `hda1` (NTFS, rund 15 GB). Dazu lege ich drei Linux-Partitionen vom Typ 83 an: `hda2` (rund 1 GB), `hda3` (rund 8 GB, als Boot-Partition markiert) und `hda4` (der Rest der Platte, rund 175 GB). Auf eine Swap-Partition verzichte ich. Alle drei Linux-Partitionen erhalten das Dateisystem ext3. Das Installationsprogramm erkennt das andere Betriebssystem und bietet Dual-Boot an.

**Fernbedienung.** Die Fernbedienung wird eingerichtet, indem zwei symbolische Links auf die TS35-Dateien zeigen: `/etc/lircd.conf` auf `/etc/vdr/remotes/Technisat-TS35/lircd.conf` und `/etc/vdr/remote.conf` auf `/etc/vdr/remotes/Technisat-TS35/remote.conf`. In der zweiten Datei füge ich am Ende eine Zeile ein: `softdevice-dfb.Up 0000000100010021`. Im VDR-Menü wird der LIRC-Port auf `com1` gestellt.

**Bootmenü.** Für Dual-Boot bekommt die GRUB-Datei `/boot/grub/menu.lst` einen zusätzlichen Eintrag für Windows XP.

**Ton.** Mit `alsamixer` werden alle Tonkanäle auf Maximum gestellt und eingeschaltet. `alsactl store` speichert die Einstellungen. Ohne diesen Schritt funktioniert die Tonausgabe, ist aber ziemlich leise.

### Funktionen

- Vollständige Installation von EasyVDR 0.6 auf einer bestimmten Hardware-Kombination
- Optionales Dual-Boot mit Windows XP
- Einrichtung der Fernbedienung TechniSat TS35 mit LIRC
- Maximale Lautstärke mit `alsamixer`
- 32 Schritte, jeweils mit einem Foto

### Voraussetzungen

- Medion Linspire MD 6202 „Digitainer“ (oder ein ähnlicher PC)
- TechniSat-SkyStar2-Karte mit der Fernbedienung TS35 und ihrem seriellen Infrarot-Empfänger
- Eine Tastatur
- Die EasyVDR-0.6-CD
- Für Dual-Boot: eine Windows-XP-Installation und ein Werkzeug, um die Windows-Partition zu sichern und zurückzuspielen (ich habe PowerQuest Drive Image verwendet)

### Installation und Verwendung

<details>
<summary>Zusammenfassung der Installationsschritte / Summary of the installation steps</summary>

1. **Vorbereitung.** Den „Linspire“-Aufkleber entfernen, damit aus dem Gerät ein „Digitainer“ wird. Die EasyVDR-0.6-CD einlegen und von ihr booten.
2. **Nur Dual-Boot: erst Windows installieren.** Windows XP vor EasyVDR installieren, und das Windows-Installationsprogramm nicht automatisch partitionieren lassen. Ich verwende eine Partition mit 15 GB. Danach diese Partition sichern (ich habe PowerQuest Drive Image und eine `.PQI`-Abbilddatei verwendet). EasyVDR zerstört die Windows-Partition bei der Installation, trotz scheinbarer Dual-Boot-Unterstützung. Die Sicherung wird später zurückgespielt.
3. **Vollautomatische Installation (ohne Dual-Boot).** Die CD bei Aufforderung entnehmen und nach erneutem Öffnen des Laufwerks wieder einlegen. Weiter mit Schritt 5.
4. **Interaktive Installation (Dual-Boot).** Die CD im Laufwerk lassen. „Interaktive Installation“ wählen, dann CFDSK, und die Partitionen wie oben beschrieben anlegen. Die Dual-Boot-Frage bestätigen, für alle drei Linux-Partitionen ext3 wählen und jeden folgenden Schritt mit Enter bestätigen. Das dauert eine Weile.
5. **Erster Start von der Festplatte.** Die Hardware wird konfiguriert. Die CD bei Aufforderung entnehmen, sonst startet das System erneut von der CD.
6. **Updates.** Vorhandene Updates werden automatisch eingespielt, danach startet das System neu.
7. **In die Konsole kommen.** Beim nächsten Start etwa bei der Meldung „mounte restliche Laufwerke“ die Tasten Strg+C drücken. Als `root` anmelden und sofort `stopvdr` eingeben, damit die Konsole nicht von der VDR-Software verdeckt wird. `mc` mit dem Befehl `mc` starten.
8. **Fernbedienung.** In `mc` die beiden symbolischen Links bearbeiten (Menü „Datei“, „Symlink bearbeiten“) und die Zeile mit F4 in die `remote.conf` einfügen, wie oben beschrieben.
9. **Nur Dual-Boot: Bootmenü.** In `/boot/grub/menu.lst` einen Eintrag ergänzen:

   ```
   title WindowsXP
   rootnoverify (hd0,0)
   makeactive
   chainloader +1
   savedefault 0
   ```

10. **Ton.** `mc` verlassen, `alsamixer` starten, alle Kanäle auf Maximum drehen, mit der Taste M einschalten und mit Esc beenden. Mit `alsactl store` speichern. Danach mit `reboot` neu starten.
11. **Nur Dual-Boot: Windows zurückspielen.** Die Sicherung der Windows-Partition zurückspielen.
12. **Erste Benutzung.** Reagiert die Fernbedienung nicht, mit der Tastatur das Menü „System“, „Einstellungen“, „Fernbedienung“, „Lirc-Einstellungen“ öffnen und „Lirc Comport“ auf `com1` stellen. Danach eine Senderkanalliste auswählen.
13. **Nur Dual-Boot:** Beim Systemstart kann im Bootmenü „WindowsXP“ gewählt werden.

</details>

### Bekannte Einschränkungen

- Die Anleitung wurde genau für diese Hardware-Kombination geschrieben. Das PDF selbst erhebt keinen Anspruch auf Vollständigkeit und Perfektion.
- Bei Dual-Boot zerstört die Installation von EasyVDR die Windows-Partition, die Sicherung ist deshalb unverzichtbar.
- Die Anleitung gibt es nur auf Deutsch, und sie beschreibt nur EasyVDR 0.6. Für spätere EasyVDR-Versionen wurde sie nicht aktualisiert.

### Versionsgeschichte

| Version | Datum | Beschreibung |
|---------|-------|--------------|
| Anleitung für EasyVDR 0.6 | 2008-11-16 | PDF mit 32 Schritten, Deutsch, im Forum vdr-portal.de veröffentlicht |

---

## Downloads

| File / Datei | Version | Date / Datum | Source / Quelle |
|---|---|---|---|
| [EasyVDR0_6-Digitainer.pdf](docs/EasyVDR0_6-Digitainer.pdf) | EasyVDR 0.6 | 2008-11-16 | vdr-portal.de forum; German / deutsch |

<!-- TODO: Vor dem Einstellen ins Repo die E-Mail-Adresse auf Deckblatt und Titelzeile des PDF entfernen oder schwärzen. Außerdem klären, ob die Produktfotos und Logos im PDF (EasyVDR, Linspire, TechniSat, Medion) und die Ratten-Grafik auf der letzten Seite im Repo bleiben dürfen. -->

---

## References / Quellen

- vdr-portal.de forum, thread with the EasyVDR 0.6 guide for the Digitainer, 2008 / Forum vdr-portal.de, Thread mit der Anleitung zu EasyVDR 0.6 auf dem Digitainer, 2008: *Link zu ergänzen / link to be added*

<!-- TODO: Link und Datum des Forenbeitrags im vdr-portal.de nachtragen. Die Seite wurde nicht geprüft. -->

---

## Notes / Hinweise

**EN:** As always, no liability. Partitioning and installing EasyVDR delete data on the hard disk, so back up everything you want to keep before you start. Some photos in the PDF, for example the system information in step 15, come from my second computer, so the processor and memory shown there differ from the Digitainer.

I thank the forum users Wicky, wbreu, uwe and maxx for their endless patience and helpfulness. The PDF is written for beginners, and I hope it helps one or two of them.

**DE:** Wie immer keine Haftung. Beim Partitionieren und Installieren von EasyVDR werden Daten auf der Festplatte gelöscht. Alles, was erhalten bleiben soll, vorher sichern. Einige Fotos im PDF, zum Beispiel die Systeminformation in Schritt 15, stammen von meinem Zweitrechner, deshalb weichen Prozessor und Speicher dort vom Digitainer ab.

Ich danke den Forennutzern Wicky, wbreu, uwe und maxx für ihre unendliche Geduld und Hilfsbereitschaft. Das PDF ist für Neueinsteiger geschrieben, und ich hoffe, dass es dem einen oder anderen hilft.

---

<sub>Project page last updated / Seite zuletzt aktualisiert: 2026-12-20</sub>
