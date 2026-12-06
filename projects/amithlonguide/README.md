# Amithlon Guide / Dual-boot installation guide for Amithlon

<!-- Titel wie in projects/README.md: "Amithlon Guide". -->

> **EN:** The Amithlon Guide is a step-by-step installation guide for installing Amithlon and AmigaOS 3.9 next to Windows XP on an x86 PC with a boot menu.
>
> **DE:** Der Amithlon Guide ist eine Schritt-für-Schritt-Installationsanleitung, mit der Amithlon und AmigaOS 3.9 neben Windows XP auf einem x86-PC mit Bootmenü installiert werden.

## Release Information / Eckdaten

| | |
|---|---|
| **Project start / Projektbeginn** | 2006-02-13 |
| **First release / Erste Veröffentlichung** | 2006-02-26 (A1K forum thread, first text version) / 2006-02-26 (A1K-Forumthread, erste Textfassung); PDF version 2006-03-08 / PDF-Fassung 2006-03-08 |
| **Latest version / Aktuelle Version** | English PDF of 2006-03-10 (with a later note in the forum thread, 2006-10); German version made in 2006, uploaded 2008-06 / Englisches PDF vom 2006-03-10 (mit späterem Hinweis im Forumthread, 2006-10); deutsche Fassung 2006 erstellt, 2008-06 hochgeladen |
| **Platform / Plattform** | x86 PC with Windows XP and Amithlon (AmigaOS 3.9) |
| **Type / Art** | Guide / Anleitung |
| **Status** | Completed / Abgeschlossen |
| **Distribution / Verbreitung** | A1K forum (thread and download area); Amiga Future issue 60, May 2006, pages 34–35 / A1K-Forum (Thread und Download-Bereich); Amiga Future Ausgabe 60, Mai 2006, Seiten 34–35 |
| **License / Lizenz** | Free; no liability for damage / Frei; keine Haftung für Schäden |
| **Related projects / Verwandte Projekte** | None / Keine |

---

## English

### Overview

The Amithlon Guide explains how to install Amithlon, which runs AmigaOS 3.9 on ordinary x86 PC hardware (software by Haage & Partner), on a PC that also keeps Windows XP. It is a step-by-step guide with 35 steps, each with a screenshot and a short text. It describes an installation on an empty hard drive, with a boot menu at start-up to choose between Amithlon and Windows XP.

The guide needs a small DOS tool disk, which I put together from freeware (FreeDOS and other tools), and the tool Rawrite to write the disk image to a 1.44 MB floppy. The guide starts with a clear warning: all data on the hard drive will be lost.

### Why it was made

In 2006 the Amiga was "dead". The retro scene was perhaps only just beginning to form, and we were the last surviving nerds, still the remainder of the dying process and not the new beginning of the retro scene. I think that is a difference. Amithlon was the last legitimate approach to a serious Amiga as a productive system, because it ran on contemporary hardware.

The guide was my attempt to describe the current updates and the installation process as simply as possible. At the end the Amiga user should have the Workbench in front of them and be able to carry on in the familiar environment, without having to deal with Linux, boot managers and the dual-boot problem. You could turn your current Windows PC into an Amiga on the side. It was the last flicker in the dying process of the Amiga.

### Background

Amithlon was officially sold in only one version, together with a smaller update package. AmigaOS 3.9 was part of Amithlon. From the middle of the 2000s support for Amithlon began to stall; legal disputes led to a stop of sales, and afterwards the community had to help itself with updates.

Typical hardware at the time was roughly an AMD Athlon XP or Duron, an Intel Pentium III, Celeron or one of the first Pentium 4, at about 1 to 1.5 GHz and mostly 128 to 512 MB of RAM.

The guide builds on tools and software by others, which are named at the end of the PDF: Amithlon (Haage & Partner), FreeDOS, Edit V0.4 (Shaun Raven), LOADLIN v1.6c (Hans Lermen), XFDISK (Florian Painke and Ulrich Mueller) and Rawrite (Mark Becker). Windows XP (Microsoft) serves as the second system on the same hard drive.

### Project History

The project began on 13 February 2006, the date of the first tool disk files. I published the Amithlon Guide on 26 February 2006 in the A1K forum, first as a text in the forum thread. On 3 March 2006 I made some cosmetic changes. On 8 March 2006 the PDF version went online. The PDF in the archive was created on 10 March 2006; on 12 March 2006 I posted a correction (a typo in step 09) and added contact details to the cover. A forum member printed the guide on 12 March 2006.

I offered the guide to Amiga Future, the last print magazine for the Amiga, because it described and solved a problem that was current for the readers at that time: Amithlon dual boot, updates and how-to. In issue 60 (May 2006, pages 34 and 35) the guide was taken over 1:1, with the pictures and the description from the PDF. For the print edition I made a German version of the PDF, at the same time as the English one. It is identical to the English guide, only the image descriptions are in German.

I uploaded the German version to the forum only later, in June 2008. This download is no longer available in the forum. The German text is still available in the Amiga Future article database: [Amithlon Installation](https://www.amigafuture.de/app.php/kb/viewarticle?a=2315). There is only the 2006 version of the guide; it was just uploaded later.

In October 2006 I added a note to step 08 (minimum size of the kernel partition, see Known Limitations).

### Technical Description

Amithlon does not start from the Windows partition. It needs its own small DOS partition with a kernel, a boot menu and a large partition that Amithlon treats as a virtual Amiga hard drive. The guide builds this layout in these phases:

1. **Windows XP first.** Windows XP is installed on a new NTFS partition of at least 1500 MB on the empty drive. Windows XP must be the first partition on the drive.
2. **Partitions with XFDISK.** From the DOS tool disk, XFDISK creates two further primary partitions: a small one for the Amithlon kernel (at least 16 MB, see Known Limitations), and a large one for AmigaOS, which gets partition type 76. The kernel partition is activated and shown, so that it is mounted as drive C: under DOS.
3. **Boot manager.** XFDISK also installs a boot manager (clear screen, simple menu, time limit 5 seconds) with one entry for Amithlon and one for Windows XP.
4. **Kernel partition.** The kernel partition is formatted with `FORMAT C: /S`. The files of the tool disk are copied to it (the existing `KERNEL.SYS` and `COMMAND.COM` must not be overwritten), and `AUTOEXEC.BAT` is edited. From the directory `isolinux` of the Amithlon CD the files `SMALLIRD.GZ`, `SMALL` and `EMUBOX.GZ` are copied to the partition.
5. **Amiga partitions.** The PC is booted from the Amithlon CD. In HDToolBox only the `amithlon.device` is selected, and inside the virtual Amiga hard drive the partitions are created, with `HD0:` bootable. The guide warns that selecting the complete hard drive instead of the virtual drive would erase the other partitions. The size of the XFDISK partition helps to find the correct drive.
6. **AmigaOS 3.9.** After a reset with both mouse buttons held (Amiga boot menu), the Amithlon CD or the Emergency CD is selected as boot device. The new partitions are quick-formatted, and AmigaOS 3.9 (full installation) is installed on `HD0:`.
7. **Start.** After removing the CD, the boot menu offers Amithlon or Windows XP.

The `AUTOEXEC.BAT` on the kernel partition contains only this:

```
echo OFF
cls
echo Starting Amithlon ...
loadlin @small
```

`loadlin @small` starts the kernel with the parameters from the file `small`, which comes from the original Amithlon distribution (copied in step 24). Its content is not covered in the guide. The kernel parameters, among them the memory limit, are set there (see Known Limitations).

### Features

- 35 steps with a screenshot and a short text for each step
- Dual-boot setup of Amithlon and Windows XP with a boot menu
- Own DOS tool disk made from freeware, with Rawrite to write the disk image
- Warnings at the risky steps (data loss, selecting the wrong drive in HDToolBox)
- Answers to common questions about hard drives and USB (see below)
- A German version of the image descriptions

### Requirements

- An x86 PC whose BIOS can boot from floppy disk and CD-ROM (check the mainboard manual). Typical hardware of the time: see Background.
- A 1.44 MB floppy disk and a floppy drive
- The files `freedos.img` and `rawrite.exe` from the archive
- Windows XP CD
- Amithlon CD (AmigaOS 3.9 is part of Amithlon)
- An empty hard drive; all existing data will be lost

### Installation and Usage

The guide is a PDF with 19 A4 pages. It is printed and followed step by step with the PC next to it. Short overview of all 35 steps:

<details>
<summary>Overview of the 35 steps</summary>

| Steps | Content |
|---|---|
| Before | Check BIOS boot settings, write `freedos.img` to a floppy with Rawrite |
| 01–05 | Boot from the Windows XP CD, delete all partitions, create a partition (at least 1500 MB), format with NTFS, install Windows XP, restart with the DOS tool disk |
| 06–13 | Start XFDISK; create the kernel partition and the AmigaOS partition (type 76); select the kernel partition and use SHOW PARTITION (it becomes drive C:) |
| 14–20 | Install the boot manager, create the entries for Amithlon and Windows XP, write boot manager and partition table, restart |
| 21–24 | Boot the DOS tool disk, `FORMAT C: /S`, copy the files, edit `AUTOEXEC.BAT`, copy `SMALLIRD.GZ`, `SMALL` and `EMUBOX.GZ` from the Amithlon CD |
| 25–28 | Boot the Amithlon CD, HDToolBox with `amithlon.device`, create the Amiga partitions (`HD0:` bootable), reset with both mouse buttons held, choose the boot device |
| 29–33 | Quick format, AmigaOS 3.9 full installation on `HD0:`, remove the CD |
| 34–35 | Restart, choose Amithlon or Windows XP in the boot menu |

</details>

**Questions answered in the forum thread (my answers, 2006-02-26):**

- Windows XP Home works.
- Resizing an existing C: partition and adding the two Amiga partitions also works, but Windows XP must be the first partition on the drive.
- A second hard drive for the Amiga works. I did it that way: the first drive holds Windows XP and the Amithlon kernel, the second drive is my old Amiga 4000 hard drive, which works without changes.
- An external USB hard drive does not work, because Amithlon cannot use USB drives at start-up. USB drivers exist for the Workbench, but they must be loaded first.

Everything is free to use. I accept no liability for damage.

### Known Limitations

- **Data loss:** The guide describes an installation on an empty hard drive. All data on the drive is lost. In HDToolBox, selecting the wrong drive erases other partitions.
- **Size of the kernel partition (note of October 2006):** The partition for the kernel must be at least 16 MB, because later kernel updates need a larger partition. In October 2006 I noted that with 8 MB everything looks fine during the installation, but the PC freezes at boot; I do not know the reason, it could be a bug in XFDISK or in FreeDOS. Step 08 of the PDF still names a minimum of 2–3 MB (24 MB are enough); the 16 MB minimum applies.
- **Memory:** If the first boot of Amithlon stops with the error "Opening Framebuffer: No such device", the cause can be too much memory. With more than 512 MB of RAM it helps to add `mem=512m` to the kernel parameters in the loadlin file `small`. 768 MB are reported to be stable; my system ran at 864 MB. With more, the graphics modes were gone (only 256 colours in VESA mode), and with the full 1 GB I got the same error as the person who asked.
- **USB:** USB drives cannot be used as boot or installation drives (see above).
- **Virtual machines:** Virtual PC 5.2 worked, but with VESA graphics and 256 colours only. A test with VMware 5.1.1 did not seem to work (report by a forum member). A forum member also pointed out that Microsoft's Virtual PC 2004 was a free download at that time; I did not test it myself.
- **Rawrite:** On one Windows XP machine, `rawrite.exe` did not work. A forum member found the Windows tool `rwwrtwin.zip` with a graphical interface, which worked there.

### Version History

| Version | Date | Notes |
|---------|------|-------|
| Text version | 2006-02-26 | First post in the A1K forum thread |
| Update | 2006-03-03 | Cosmetic changes |
| PDF version | 2006-03-08 | PDF online |
| PDF (corrected) | 2006-03-10 | PDF file in the archive; typo in step 09 corrected, contact details added to the cover (posted 2006-03-12) |
| Amiga Future 60 | 2006-05 | Guide printed 1:1 on pages 34–35, image descriptions in German |
| Note on step 08 | 2006-10 | Kernel partition minimum 16 MB |
| German version | 2006 (uploaded 2008-06) | Made in 2006 for the Amiga Future print edition, same as the English guide with image descriptions in German; uploaded to the forum in 2008, download no longer there |

---

## Deutsch

### Übersicht

Der Amithlon Guide erklärt, wie man Amithlon mit AmigaOS 3.9 auf normaler x86-PC-Hardware laufen lässt (Software von Haage & Partner), auf dem zusätzlich Windows XP installiert ist. Es ist eine Schritt-für-Schritt-Anleitung mit 35 Schritten, jeweils mit einem Bildschirmfoto und einem kurzen Text. Sie beschreibt eine Installation auf einer leeren Festplatte, mit einem Bootmenü beim Start, in dem man zwischen Amithlon und Windows XP wählt.

Für die Anleitung braucht man eine kleine DOS-Tooldisk, die ich aus Freeware (FreeDOS und weiteren Werkzeugen) zusammengestellt habe, und das Programm Rawrite, um das Disk-Image auf eine 1,44-MB-Diskette zu schreiben. Die Anleitung beginnt mit einer deutlichen Warnung: Alle Daten auf der Festplatte gehen verloren.

### Warum es entstand

2006 war der Amiga „tot“. Die Retroszene begann sich vielleicht gerade erst zu formen, und wir waren die letzten überlebenden Nerds, also noch der Rest im Sterbeprozess und nicht der Neuanfang der Retroszene. Ich meine, das ist ein Unterschied. Amithlon war der letzte legitime Ansatz für einen ernstzunehmenden Amiga als Produktivsystem, weil er auf zeitgemäßer Hardware aufsetzte.

Der Guide war mein Versuch, die aktuellen Updates und den Installationsprozess so einfach wie möglich zu beschreiben. Am Ende sollte der Amiga-Nutzer seine Workbench vor sich haben und in der gewohnten Umgebung weiterarbeiten können, ohne sich mit Linux, Bootmanagern und der Dual-Boot-Problematik auseinandersetzen zu müssen. Man konnte seinen aktuellen Windows-Rechner nebenbei zu einem Amiga machen. Es war das letzte Aufzucken im Sterbeprozess des Amiga.

### Hintergrund

Amithlon wurde offiziell nur in einer Version vertrieben, zusammen mit einem kleineren Update-Paket. AmigaOS 3.9 war Bestandteil von Amithlon. Ab Mitte der 2000er begann der Support für Amithlon zu stocken; rechtliche Streitigkeiten führten zu einem Verkaufsstopp, danach musste sich die Community selbst mit Updates helfen.

Typische Hardware der Zeit war ungefähr ein AMD Athlon XP oder Duron, ein Intel Pentium III, Celeron oder einer der ersten Pentium 4, mit etwa 1 bis 1,5 GHz und meist 128 bis 512 MB RAM.

Die Anleitung baut auf Werkzeugen und Software anderer auf, die am Ende des PDF genannt sind: Amithlon (Haage & Partner), FreeDOS, Edit V0.4 (Shaun Raven), LOADLIN v1.6c (Hans Lermen), XFDISK (Florian Painke und Ulrich Mueller) und Rawrite (Mark Becker). Windows XP (Microsoft) dient als zweites System auf derselben Festplatte.

### Projektgeschichte

Das Projekt begann am 13. Februar 2006, dem Datum der ersten Tooldisk-Dateien. Ich habe den Amithlon Guide am 26. Februar 2006 im A1K-Forum veröffentlicht, zunächst als Text im Forumthread. Am 3. März 2006 habe ich einige kosmetische Änderungen gemacht. Am 8. März 2006 kam die PDF-Fassung online. Das PDF im Archiv wurde am 10. März 2006 erstellt; am 12. März 2006 habe ich eine Korrektur (ein Tippfehler in Schritt 09) gemeldet und Kontaktdaten auf dem Deckblatt ergänzt. Ein Forumsmitglied hat die Anleitung am 12. März 2006 ausgedruckt.

Ich habe den Guide der Amiga Future angeboten, dem letzten Printmedium für den Amiga, weil er ein Problem beschrieb und löste, das für die Leserinnen und Leser zu der Zeit aktuell war: Amithlon-Dualboot, Updates und How-to. In Ausgabe 60 (Mai 2006, Seiten 34 und 35) wurde der Guide 1:1 übernommen, mit den Bildern und der Beschreibung aus dem PDF. Für die Printausgabe habe ich eine deutsche Fassung des PDF erstellt, zur gleichen Zeit wie die englische. Sie entspricht dem englischen Guide, nur die Bildbeschreibungen sind auf Deutsch.

Die deutsche Fassung habe ich erst später, im Juni 2008, im Forum hochgeladen. Dieser Download ist im Forum nicht mehr vorhanden. Der deutsche Text ist noch in der Artikeldatenbank der Amiga Future zu finden: [Amithlon Installation](https://www.amigafuture.de/app.php/kb/viewarticle?a=2315). Es gibt nur die Version von 2006; sie wurde lediglich später hochgeladen.

Im Oktober 2006 habe ich einen Hinweis zu Schritt 08 ergänzt (Mindestgröße der Kernel-Partition, siehe Bekannte Einschränkungen).

### Technische Beschreibung

Amithlon startet nicht von der Windows-Partition. Es braucht eine eigene kleine DOS-Partition mit Kernel, ein Bootmenü und eine große Partition, die Amithlon als virtuelle Amiga-Festplatte behandelt. Die Anleitung baut dieses Layout in diesen Phasen auf:

1. **Zuerst Windows XP.** Windows XP wird auf einer neuen NTFS-Partition von mindestens 1500 MB auf der leeren Festplatte installiert. Windows XP muss die erste Partition der Festplatte sein.
2. **Partitionen mit XFDISK.** Von der DOS-Tooldisk legt XFDISK zwei weitere primäre Partitionen an: eine kleine für den Amithlon-Kernel (mindestens 16 MB, siehe Bekannte Einschränkungen) und eine große für AmigaOS mit dem Partitionstyp 76. Die Kernel-Partition wird aktiviert und eingeblendet, sodass sie unter DOS als Laufwerk C: erscheint.
3. **Bootmanager.** XFDISK installiert außerdem einen Bootmanager (Clear Screen, Simple Menu, Time Limit 5 Sekunden) mit je einem Eintrag für Amithlon und Windows XP.
4. **Kernel-Partition.** Die Kernel-Partition wird mit `FORMAT C: /S` formatiert. Die Dateien der Tooldisk werden hinein kopiert (die vorhandenen `KERNEL.SYS` und `COMMAND.COM` dürfen nicht überschrieben werden), und die `AUTOEXEC.BAT` wird bearbeitet. Aus dem Verzeichnis `isolinux` der Amithlon-CD werden die Dateien `SMALLIRD.GZ`, `SMALL` und `EMUBOX.GZ` auf die Partition kopiert.
5. **Amiga-Partitionen.** Der PC wird von der Amithlon-CD gestartet. In der HDToolBox wird nur das `amithlon.device` gewählt, und innerhalb der virtuellen Amiga-Festplatte werden die Partitionen angelegt, mit `HD0:` bootfähig. Die Anleitung warnt, dass die Wahl der gesamten Festplatte statt der virtuellen Festplatte die anderen Partitionen löscht. Die Größe der XFDISK-Partition hilft, das richtige Laufwerk zu finden.
6. **AmigaOS 3.9.** Nach einem Reset mit gedrückten beiden Maustasten (Amiga-Bootmenü) wird die Amithlon-CD oder die Emergency-CD als Boot-Gerät gewählt. Die neuen Partitionen werden schnell formatiert, und AmigaOS 3.9 (volle Installation) wird auf `HD0:` installiert.
7. **Start.** Nach dem Entfernen der CD bietet das Bootmenü Amithlon oder Windows XP an.

Die `AUTOEXEC.BAT` auf der Kernel-Partition enthält nur dies:

```
echo OFF
cls
echo Starting Amithlon ...
loadlin @small
```

`loadlin @small` startet den Kernel mit den Parametern aus der Datei `small`, die aus der originalen Amithlon-Distribution stammt (in Schritt 24 kopiert). Ihr Inhalt wird im Guide nicht behandelt. Dort werden die Kernel-Parameter gesetzt, darunter die Speichergrenze (siehe Bekannte Einschränkungen).

### Funktionen

- 35 Schritte mit je einem Bildschirmfoto und einem kurzen Text
- Dual-Boot-Einrichtung von Amithlon und Windows XP mit Bootmenü
- Eigene DOS-Tooldisk aus Freeware, mit Rawrite zum Schreiben des Disk-Images
- Warnungen an den riskanten Stellen (Datenverlust, falsches Laufwerk in der HDToolBox)
- Antworten auf häufige Fragen zu Festplatten und USB (siehe unten)
- Eine deutsche Fassung der Bildbeschreibungen

### Voraussetzungen

- Ein x86-PC, dessen BIOS von Diskette und CD-ROM booten kann (siehe Mainboard-Handbuch). Typische Hardware der Zeit: siehe Hintergrund.
- Eine 1,44-MB-Diskette und ein Diskettenlaufwerk
- Die Dateien `freedos.img` und `rawrite.exe` aus dem Archiv
- Windows-XP-CD
- Amithlon-CD (AmigaOS 3.9 ist Bestandteil von Amithlon)
- Eine leere Festplatte; alle vorhandenen Daten gehen verloren

### Installation und Verwendung

Die Anleitung ist ein PDF mit 19 A4-Seiten. Man druckt sie aus und folgt ihr Schritt für Schritt neben dem PC. Kurzer Überblick über alle 35 Schritte:

<details>
<summary>Überblick über die 35 Schritte</summary>

| Schritte | Inhalt |
|---|---|
| Vorher | BIOS-Bootreihenfolge prüfen, `freedos.img` mit Rawrite auf eine Diskette schreiben |
| 01–05 | Von der Windows-XP-CD starten, alle Partitionen löschen, Partition anlegen (mindestens 1500 MB), mit NTFS formatieren, Windows XP installieren, mit der DOS-Tooldisk neu starten |
| 06–13 | XFDISK starten; Kernel-Partition und AmigaOS-Partition (Typ 76) anlegen; Kernel-Partition auswählen und SHOW PARTITION verwenden (sie wird zu Laufwerk C:) |
| 14–20 | Bootmanager installieren, Einträge für Amithlon und Windows XP anlegen, Bootmanager und Partitionstabelle schreiben, neu starten |
| 21–24 | DOS-Tooldisk starten, `FORMAT C: /S`, Dateien kopieren, `AUTOEXEC.BAT` bearbeiten, `SMALLIRD.GZ`, `SMALL` und `EMUBOX.GZ` von der Amithlon-CD kopieren |
| 25–28 | Amithlon-CD starten, HDToolBox mit `amithlon.device`, Amiga-Partitionen anlegen (`HD0:` bootfähig), Reset mit beiden gedrückten Maustasten, Boot-Gerät wählen |
| 29–33 | Schnellformatierung, AmigaOS 3.9 volle Installation auf `HD0:`, CD entfernen |
| 34–35 | Neu starten, im Bootmenü Amithlon oder Windows XP wählen |

</details>

**Fragen, die im Forumthread beantwortet wurden (meine Antworten, 2006-02-26):**

- Windows XP Home funktioniert.
- Eine bestehende C:-Partition zu verkleinern und die beiden Amiga-Partitionen hinzuzufügen funktioniert ebenfalls, aber Windows XP muss die erste Partition auf der Festplatte sein.
- Eine zweite Festplatte für den Amiga funktioniert. So habe ich es gemacht: Die erste Festplatte enthält Windows XP und den Amithlon-Kernel, die zweite ist meine alte Amiga-4000-Festplatte, die ohne Änderungen funktioniert.
- Eine externe USB-Festplatte funktioniert nicht, weil Amithlon beim Start keine USB-Laufwerke nutzen kann. Für die Workbench gibt es USB-Treiber, sie müssen aber zuerst geladen werden.

Alles ist frei nutzbar. Ich übernehme keine Haftung für Schäden.

### Bekannte Einschränkungen

- **Datenverlust:** Die Anleitung beschreibt eine Installation auf einer leeren Festplatte. Alle Daten auf der Festplatte gehen verloren. Wählt man in der HDToolBox das falsche Laufwerk, werden andere Partitionen gelöscht.
- **Größe der Kernel-Partition (Hinweis vom Oktober 2006):** Die Partition für den Kernel muss mindestens 16 MB groß sein, weil spätere Kernel-Updates eine größere Partition brauchen. Im Oktober 2006 habe ich notiert, dass mit 8 MB bei der Installation alles gut aussieht, der PC aber beim Start hängen bleibt; den Grund kenne ich nicht, es könnte ein Fehler in XFDISK oder in FreeDOS sein. In Schritt 08 des PDF steht noch ein Minimum von 2–3 MB (24 MB genügen); es gilt das Minimum von 16 MB.
- **Speicher:** Bricht der erste Start von Amithlon mit der Fehlermeldung „Opening Framebuffer: No such device“ ab, kann zu viel Speicher die Ursache sein. Bei mehr als 512 MB RAM hilft es, `mem=512m` zu den Kernel-Parametern in der LOADLIN-Datei `small` hinzuzufügen. 768 MB gelten als stabil; mein System lief mit 864 MB. Bei mehr waren die Grafikmodi weg (nur 256 Farben im VESA-Modus), und mit dem vollen 1 GB bekam ich denselben Fehler wie die fragende Person.
- **USB:** USB-Laufwerke können nicht als Boot- oder Installationslaufwerk genutzt werden (siehe oben).
- **Virtuelle Maschinen:** Virtual PC 5.2 funktionierte, aber nur mit VESA-Grafik und 256 Farben. Ein Test mit VMware 5.1.1 schien nicht zu funktionieren (Bericht eines Forumsmitglieds). Ein Forumsmitglied wies außerdem darauf hin, dass Microsofts Virtual PC 2004 damals kostenlos zu laden war; ich habe es selbst nicht getestet.
- **Rawrite:** Auf einem Windows-XP-Rechner funktionierte `rawrite.exe` nicht. Ein Forumsmitglied fand das Windows-Programm `rwwrtwin.zip` mit grafischer Oberfläche, das dort funktionierte.

### Versionsgeschichte

| Version | Datum | Beschreibung |
|---------|-------|--------------|
| Textfassung | 2006-02-26 | Erster Beitrag im A1K-Forumthread |
| Update | 2006-03-03 | Kosmetische Änderungen |
| PDF-Fassung | 2006-03-08 | PDF online |
| PDF (korrigiert) | 2006-03-10 | PDF-Datei im Archiv; Tippfehler in Schritt 09 korrigiert, Kontaktdaten auf dem Deckblatt ergänzt (gemeldet am 2006-03-12) |
| Amiga Future 60 | 2006-05 | Guide 1:1 auf den Seiten 34–35 gedruckt, Bildbeschreibungen auf Deutsch |
| Hinweis zu Schritt 08 | 2006-10 | Kernel-Partition mindestens 16 MB |
| Deutsche Fassung | 2006 (hochgeladen 2008-06) | 2006 für die Amiga-Future-Printausgabe erstellt, entspricht dem englischen Guide mit deutschen Bildbeschreibungen; 2008 im Forum hochgeladen, Download nicht mehr dort |

---

## Gallery / Galerie

### Photos / Fotos

<!-- TODO: Verwendung ist vom Autor freigegeben. Noch zu klären: welche Bilder (Deckblatt des Guide, Foto des Testsystems, Startbildschirm von Amithlon, Bootmenü) und woher. Bildunterschriften mit Jahr. -->

### Screenshots

<!-- TODO: Die 35 Bildschirmfotos stehen im PDF (Verwendung freigegeben). Welche einzelnen (zum Beispiel XFDISK-Partitionstabelle, Bootmenü, HDToolBox) als eigene Dateien ins Repo sollen, klären. -->

### Documents / Dokumente

<!-- TODO: Scans aus Amiga Future 60 kommen nicht ins Repo, nur Verweise (siehe Quellen). -->

---

## Downloads

---

## References / Quellen

- A1K forum, "THE AMITHLON-GUIDE", thread by Ratte, first post 2006-02-26: 

<https://www.a1k.org/forum/index.php?threads/7054/>

- Amiga Future issue 60 (May 2006), pages 34 and 35 (links from the forum thread): 

<http://www.amigafuture.de/kb.php?mode=article&k=1495&start=0&page_num=34> and <http://www.amigafuture.de/kb.php?mode=article&k=1495&start=0&page_num=35>

- Amiga Future article database, "Amithlon Installation": 

<https://www.amigafuture.de/app.php/kb/viewarticle?a=2315>

- Amithlon-Guide.pdf, "step by step installation", André "Ratte" Pfeiffer, 2006 (19 pages)

---

## Notes / Hinweise

**EN:** My thanks go to my friends Harry and Jeff, who are named at the end of the guide. Thanks also to the forum members who commented on the guide and added tips: DrZarkov (who reported a working Amithlon installation after following the guide and asked for kernel updates and Workbench add-ons as a follow-up), aPEX (VMware test, Rawrite alternative), Apache2k (Virtual PC 2004 tip) and AmpZilla, and to the guest who reported the framebuffer error. Trademarks: Microsoft Windows is a registered trademark of Microsoft Corporation, AMIGA and the AMIGA logo are registered trademarks of Amiga Inc., AMIthlon is Haage & Partner software, FreeDOS is a trademark of Jim Hall (as stated in the guide).

**DE:** Mein Dank gilt meinen Freunden Harry und Jeff, die am Ende der Anleitung genannt sind. Dank auch den Forumsmitgliedern, die die Anleitung kommentiert und Tipps ergänzt haben: DrZarkov (berichtete von einer funktionierenden Amithlon-Installation nach der Anleitung und wünschte sich als Fortsetzung Kernel-Updates und Workbench-Erweiterungen), aPEX (VMware-Test, Rawrite-Alternative), Apache2k (Hinweis auf Virtual PC 2004) und AmpZilla, sowie dem Gast, der den Framebuffer-Fehler gemeldet hat. Markenhinweise: Microsoft Windows ist eine eingetragene Marke der Microsoft Corporation, AMIGA und das AMIGA-Logo sind eingetragene Marken von Amiga Inc., AMIthlon ist Software von Haage & Partner, FreeDOS ist eine Marke von Jim Hall (wie im Guide angegeben).

---

<sub>Project page last updated / Seite zuletzt aktualisiert: 2026-12-06</sub>
