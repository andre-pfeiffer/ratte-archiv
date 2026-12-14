# ReKickIt / Kickstart mapper for the Amiga 4000 onboard Fast RAM

> **EN:** ReKickIt is a tool for the Amiga 4000 that runs a Kickstart from the Fast RAM on the mainboard, without an MMU and without the MapROM function of an accelerator card. It was meant as a replacement for ReKick/KickIt, and at the moment it is a tool that comes with its own Kickstart.
>
> **DE:** ReKickIt ist ein Werkzeug für den Amiga 4000, das ein Kickstart aus dem Fast RAM auf dem Mainboard ausführt, ohne MMU und ohne die MapROM-Funktion einer Beschleunigerkarte. Es war als Ersatz für ReKick/KickIt gedacht und ist im Moment ein Werkzeug, das ein eigenes Kickstart mitbringt.

## Release Information / Eckdaten

| | |
|---|---|
| **Project start / Projektbeginn** | 2013-03 |
| **First release / Erste Veröffentlichung** | No public release; first internal test version 2013-03-24 / Keine öffentliche Veröffentlichung; erste interne Testversion am 2013-03-24 |
| **Latest version / Aktuelle Version** | no version number given; last internal test package `TESTROMS.LHA` (2013-07) / keine Versionsnummer angegeben; letztes internes Testpaket `TESTROMS.LHA` (2013-07) |
| **Platform / Plattform** | Amiga 4000 with at least 1 MB Fast RAM on the mainboard; CPU irrelevant (EC030 at 25 MHz is enough, no MMU needed) / Amiga 4000 mit mindestens 1 MB Fast RAM auf dem Mainboard; CPU egal (EC030 mit 25 MHz genügt, keine MMU nötig) |
| **Type / Art** | Software (tool with included Kickstart / Werkzeug mit mitgeliefertem Kickstart) |
| **Status** | In progress / In Arbeit |
| **Distribution / Verbreitung** | Internal development versions, never released; loader source in this archive / Interne Entwicklungsversionen, nie veröffentlicht; Quelltext des Laders in diesem Archiv |
| **License / Lizenz** | Loader source: free to use; Kickstart images are subject to copyright / Quelltext des Laders: frei verwendbar; Kickstart-Images unterliegen dem Urheberrecht |
| **Related projects / Verwandte Projekte** | [OneShoot](../oneshoot/) · [romboot.library](../romboot/) · [Kickstart 3.9](../kickstart3x/) |

---

## English

### Overview

ReKickIt is a small tool for the Amiga 4000. It runs a Kickstart from the Fast RAM on the mainboard, so that a Kickstart can be tested without an MMU and without a MapROM function. The tool needs an Amiga 4000 with at least 1 MB Fast RAM on the mainboard. The CPU does not matter; an EC030 card at 25 MHz is enough. It also changes `romboot` and shows a blue boot screen with a Boing Ball.

ReKickIt consists of two parts: the loader `rekickit.s`, a small assembler program, and a Kickstart whose `exec.library` and `expansion.library` I still adapt by hand. The Kickstart is built into the program, so ReKickIt is not standalone yet.

### Why it was made

The question was: how can I test custom Kickstarts on an A4000 that has no MapROM function? An A4000 with an EC030 or an Apollo TK has none, and with the means I had, testing custom Kickstarts did not work. ReKickIt should start on every A4000 that has at least 1 MB Fast RAM on the mainboard.

ReKick and KickIt were made for the Amiga 500 and 2000. Neither needs an MMU or a MapROM function, but both need a Kickstart ROM image that is prepared for the target area in Fast RAM and compiled for it. ReKickIt works the same way for the A4000 and needs a kickfile compiled for `$07F80000`.

I started it as a small work-in-progress project and called it a plaything at first. The goal I gave in the thread was a replacement for ReKick on the A3000 and A4000. ReKickIt builds indirectly on [OneShoot](../oneshoot/) from 2009. <!-- TODO: Was wurde von OneShoot übernommen (Technik, Code, Idee)? -->

<!-- TODO: Autoren von ReKick und KickIt verifizieren (vermutlich Commodore, nicht durch eine Primärquelle belegt). -->

### Background

An A4000 with an EC030 or an Apollo TK has no MapROM function. For this reason, I could not test custom Kickstarts on such machines with the means I had. The Fast RAM on the A4000 mainboard lies at `$07000000`–`$08000000`, and ReKickIt uses the top of this range.

### Project History

The header of the loader source `rekickit.s` is dated 23 March 2013. The next day, on 24 March 2013, I shared the first test version in my development thread "REKICKIT - A4000" on a1k.org (attachment `RKI.LHA`), as an internal development version that was never released. I use March 2013 as the project start. This test version had no `scsi.device`, so the machine stopped at the boot screen unless a hard disk was connected to another controller (an accelerator or IDE/SCSI controller, or USB-SCSI via a Deneb). I built it this way for testing.

On 16 April 2013, I posted a new version (`REKICKIT.zip`). What exactly changed compared to `RKI.LHA` is no longer documented. The same day, the forum user echo asked whether the tool needs an MMU. I answered that it does not: an A4000 with memory at `$07000000`–`$08000000` and an EC030 card at 25 MHz is enough. I called it a plaything, with a replacement for ReKick on the A3000 and A4000 as the aim.

On 3 July 2013, I posted an update with `romboot` 43.2. It can be called from the CLI on an A4000 with at least 1 MB Fast RAM on the mainboard, and the CPU does not matter, also without an MMU. In an emergency, UAE in such a configuration is enough. The attachment was named `REKICKIT.PDF`, and the extension `.PDF` had to be removed after the download.

In July 2013, I discussed the design of the boot screen in the thread. The Boing Ball boot screen belongs to the July versions. I first showed a mock-up and made clear that it was a fake. Then I drew a version from within the bootstrap, and in the end, I used the blue background of the 3.9 ClassicROM (V45.59) from the forum. On 21 July 2013, I posted `TESTROMS.LHA` with `romboot` 43.2 (SD card, compiled into the ReKickIt ROM as a test on real hardware) and 43.3 (disk look, final).

On 22 May 2015, I gave AMike the files for his A4000. As far as I know, he reported no test results or feedback. The thread ends on 25 May 2015.

Development did not stop because of technical problems. In 2015, my second child was born, and I had to give up my hobby room for a second children's room. I stored all my Amiga hardware in the cellar, so further development and tests were practically paused. ReKickIt is not abandoned; it is still in development.


### Technical Description

ReKickIt consists of the loader `rekickit.s` and a Kickstart image. The loader is a small assembler program. Its header calls it a Kickstart mapper for the onboard Fast RAM of the A4000 and says that it requires a kickfile compiled for `$07F80000`. The Kickstart image is built into the program when it is assembled. The source is in [`src/rekickit.s`](src/rekickit.s). The loader works in four stages:

1. **Copy to Chip RAM:** it allocates Chip RAM for its second part (`COLDCODE`) and the Kickstart image and copies both there. After a reset, they can be reached there through the cold start vector.
2. **Supervisor mode:** it switches off interrupts and DMA, sets the ColdCapture pointer in the exec base to the copy in Chip RAM, recalculates the exec checksum and starts a ColdReboot.
3. **Reset:** the running Kickstart (the 3.1 ROM in my machine) calls `COLDCODE` once through ColdCapture, because it sets the pointer back to zero.
4. **Start of the new Kickstart:** `COLDCODE` clears the addresses `$0` and `$4`, so that a new exec structure is built, and switches off interrupts, DMA and caches. It sets the VBR to zero, copies the 512 KB Kickstart to `$07F80000`, clears all registers, sets the background colour and jumps to `$07F800D2`. The source names `$00F800D2` as the corresponding address in the ROM, for debugging.

My comments in the source say that the original ROM has already configured the controller when the tool is called, and that the onboard memory can be addressed like Slow RAM at that point. I had also considered building a few performance hacks directly into the loader, and the comment about setting up the Ramsey before the start refers to this.

The Kickstart image carries the changes in `romboot`, `expansion.library` and `exec.library`. I adapt `exec.library` and `expansion.library` by hand. I build such Kickstart versions with the tools romsplit and Remus by Doobrey, and I named the folder for them "Kickfactory" for fun. The image built into the loader is called `USBKICK`. It is based on the OS 3.9 updates and the Boing Bag updates, and it contains `romboot` with the Boing Ball. In this version, `scsi.device` is missing (despite its name, this is the IDE driver), and the system boots from a USB stick. The changes of the 2013 test version, from my first post in the development thread:

- **`romboot`:** the known blue boot screen, version changed from 40.1 to 41.0 so that the version can be queried.
- **`expansion.library`:** the detection of onboard memory changed from `$07000000`–`$08000000` (16 MB) to `$07000000`–`$07F00000` (15 MB).
- **`exec.library`:** the copyright text now says "2013 .. Experimental Release". The ROMTAG scan changed from `$00F80000`–`$01000000` to `$07F80000`–`$08000000`. The reset routine changed from `$01000000` to `$08000000`, at that time for soft reset only. The Slowmem detection is used for the 1 MB at `$07F00000`–`$08000000`, because `SetPatch` evidently needs a memory list entry for the area when the Kickstart lies at `$07F80000`.

The Kickstart therefore lies in the top 512 KB of the Fast RAM on the mainboard, `$07F80000`–`$08000000`.

My USB boot stick starts it from the beginning of its startup sequence: it queries the version of `strap`, and if the version is 41, it calls `ReKickIt`. As a result, all Chip RAM is accessible, and all vectors are in the Fast RAM.

<details>
<summary>Startup sequence (as posted in 2013) / Startup-Sequence (wie 2013 eingestellt)</summary>

```
C:Version >NIL: strap 41
if WARN
  SYS:REKICKIT
endif
...
C:SetPatch NOROMUPDATE
...
```

</details>

### Features

- Runs a Kickstart from the Fast RAM on the A4000 mainboard (`$07F80000`–`$08000000`)
- Needs no MMU and no MapROM function
- Starts on every A4000 with at least 1 MB Fast RAM on the mainboard
- Called from the CLI
- Changed `romboot` with a blue boot screen and a Boing Ball
- Gives access to all Chip RAM and puts the vectors into the Fast RAM (with the startup sequence above)

### Requirements

- Amiga 4000 with at least 1 MB Fast RAM on the mainboard (`$07000000`–`$08000000`)
- CPU: any, an EC030 at 25 MHz is enough, no MMU needed
- A running system with the ROM Kickstart (3.1 in my case), from which the loader is called
- Enough free Chip RAM for the loader and the 512 KB Kickstart image
- A way to boot a system: the Kickstart image has no `scsi.device` (the IDE driver), so the system boots from a USB stick or from a hard disk on another controller
- Alternatively UAE in a configuration like this (emergency solution)

### Installation and Usage

ReKickIt has no public release. The internal development version `REKICKIT.PDF` of 2013-07-03 is a renamed program, and the extension `.PDF` had to be removed after the download. The program is called from the CLI. <!-- TODO: Genaue Schritte (welche Datei, welches Kickstart, Aufruf, Optionen)? -->

### Known Limitations

- It is not standalone. The Kickstart image is built into the program, and the kickfile has to be compiled for `$07F80000`.
- I still adapt `exec.library` and `expansion.library` by hand. An automatic adaptation while loading does not exist yet.
- The 2013 test version had no `scsi.device` and used soft reset only.
- Not done yet: an entry (FakeMem or `AllocAbs`) that marks the area as used, and a standalone tool without a built-in Kickstart. In 2013, I also planned a mirror of the firmware area `$00F00000`–`$00F80000` to `$07F00000`, so that 060 boot code can be tested without flashing a card such as a MK2. <!-- TODO: Status der Firmware-Spiegelung und der Hard-Reset-Unterstützung klären. -->
- Tested systems: Amiga 4000 and WinUAE. The `TESTROMS.LHA` version was tested on real hardware. AMike was going to test on his A4000, but no results are known. Further configurations are not documented.

### Version History

| Version | Date | Notes |
|---------|------|-------|
| no number given | 2013-03-23 | Loader source `rekickit.s` (date in the source header) |
| no number given | 2013-03-24 | First test version `RKI.LHA` (293.8 KB), no `scsi.device` |
| no number given | 2013-04-16 | New version `REKICKIT.zip` (290.4 KB); differences to `RKI.LHA` are no longer documented |
| no number given | 2013-07-03 | `REKICKIT.PDF` (512.4 KB, renamed program), `romboot` 43.2 "drm_blue_edition", called from the CLI |
| no number given | 2013-07-21 | `TESTROMS.LHA` (588.5 KB) with `romboot` 43.2 (SD card, test on real hardware) and 43.3 (disk look, final) |

All versions are internal development versions, never released.

---

## Deutsch

### Übersicht

ReKickIt ist ein kleines Werkzeug für den Amiga 4000. Es führt ein Kickstart aus dem Fast RAM auf dem Mainboard aus, sodass ein Kickstart ohne MMU und ohne MapROM-Funktion getestet werden kann. Das Werkzeug braucht einen Amiga 4000 mit mindestens 1 MB Fast RAM auf dem Mainboard. Die CPU spielt keine Rolle, eine EC030-Karte mit 25 MHz genügt. Außerdem verändert es `romboot` und zeigt einen blauen Bootscreen mit Boing Ball.

ReKickIt besteht aus zwei Teilen: dem Lader `rekickit.s`, einem kleinen Assemblerprogramm, und einem Kickstart, dessen `exec.library` und `expansion.library` ich noch von Hand anpasse. Das Kickstart ist in das Programm eingebunden, deshalb ist ReKickIt noch nicht eigenständig.

### Warum es entstand

Die Frage war: Wie teste ich eigene Kickstarts auf einem A4000, der keine MapROM-Funktion hat? Ein A4000 mit EC030 oder Apollo TK hat keine, und mit den Mitteln, die ich hatte, ließ sich das Testen eigener Kickstarts nicht durchführen. ReKickIt sollte auf jedem A4000 starten, der mindestens 1 MB Fast RAM auf dem Mainboard hat.

ReKick und KickIt wurden für den Amiga 500 und 2000 gemacht. Beide brauchen weder eine MMU noch eine MapROM-Funktion, aber beide brauchen ein Kickstart-ROM-Image, das für den Zielbereich im Fast RAM vorbereitet und dafür kompiliert wurde. ReKickIt arbeitet beim A4000 genauso und braucht ein Kickfile, das für `$07F80000` kompiliert wurde.

Ich habe es als kleines Work-in-progress-Projekt begonnen und zunächst als Spielerei bezeichnet. Das Ziel, das ich im Thread genannt habe, war ein Ersatz für ReKick auf dem A3000 und A4000. ReKickIt baut indirekt auf [OneShoot](../oneshoot/) von 2009 auf. <!-- TODO: Was wurde von OneShoot übernommen (Technik, Code, Idee)? -->

### Hintergrund

Ein A4000 mit EC030 oder Apollo TK hat keine MapROM-Funktion. Deshalb konnte ich eigene Kickstarts auf solchen Maschinen mit den Mitteln, die ich hatte, nicht testen. Das Fast RAM auf dem A4000-Mainboard liegt bei `$07000000`–`$08000000`, und ReKickIt nutzt das obere Ende dieses Bereichs.

### Projektgeschichte

Der Kopf des Lader-Quelltexts `rekickit.s` ist auf den 23. März 2013 datiert. Am nächsten Tag, dem 24. März 2013, habe ich die erste Testversion in meinem Entwicklungsthread „REKICKIT - A4000“ auf a1k.org bereitgestellt (Anhang `RKI.LHA`), als interne Entwicklungsversion, die nie veröffentlicht wurde. Als Projektbeginn verwende ich den März 2013. Diese Testversion hatte kein `scsi.device`, sodass der Rechner am Bootscreen stehen blieb, wenn keine Festplatte an einem anderen Controller hing (Beschleuniger- oder IDE/SCSI-Controller oder USB-SCSI über ein Deneb). Ich habe es zum Testen so aufgebaut.

Am 16. April 2013 habe ich eine neue Version eingestellt (`REKICKIT.zip`). Was sich genau gegenüber `RKI.LHA` geändert hat, ist nicht mehr dokumentiert. Am selben Tag fragte der Forennutzer echo, ob das Werkzeug zwingend eine MMU braucht. Ich habe geantwortet, dass das nicht der Fall ist: Ein A4000 mit Speicher bei `$07000000`–`$08000000` und eine EC030-Karte mit 25 MHz genügen. Ich nannte es eine Spielerei, mit einem Ersatz für ReKick auf dem A3000 und A4000 als Ziel.

Am 3. Juli 2013 habe ich ein Update mit `romboot` 43.2 eingestellt. Es lässt sich auf einem A4000 mit mindestens 1 MB Fast RAM auf dem Mainboard von der CLI aus aufrufen, die CPU ist egal, auch ohne MMU. Notfalls reicht UAE in einer solchen Konfiguration. Der Anhang hieß `REKICKIT.PDF`, und die Endung `.PDF` musste nach dem Download entfernt werden.

Im Juli 2013 habe ich die Gestaltung des Bootscreens im Thread besprochen. Der Boing-Ball-Bootscreen gehört zu den Juli-Versionen. Zuerst zeigte ich ein Mockup und machte deutlich, dass es eine Fälschung ist. Danach malte ich eine Version aus dem Bootstrap heraus, und am Ende verwendete ich den blauen Hintergrund des 3.9-ClassicROM (V45.59) aus dem Forum. Am 21. Juli 2013 habe ich `TESTROMS.LHA` eingestellt, mit `romboot` 43.2 (SD-Karte, als Test auf echter Hardware ins ReKickIt-ROM kompiliert) und 43.3 (Disk-Optik, final).

Am 22. Mai 2015 habe ich AMike die Dateien für seinen A4000 gegeben. Soweit ich weiß, hat er keine Testergebnisse oder Rückmeldungen geliefert. Der Thread endet am 25. Mai 2015.

Die Entwicklung endete nicht wegen technischer Probleme. 2015 kam mein zweites Kind, und ich musste meinen Hobbyraum für ein zweites Kinderzimmer aufgeben. Meine gesamte Amiga-Hardware habe ich im Keller eingelagert, sodass Weiterentwicklung und Tests praktisch pausierten. ReKickIt ist nicht aufgegeben; es ist weiter in Entwicklung.


### Technische Beschreibung

ReKickIt besteht aus dem Lader `rekickit.s` und einem Kickstart-Image. Der Lader ist ein kleines Assemblerprogramm. Sein Kopf nennt ihn einen Kickstart-Mapper für das Onboard-Fast-RAM des A4000 und sagt, dass ein Kickfile nötig ist, das für `$07F80000` kompiliert wurde. Das Kickstart-Image wird beim Assemblieren in das Programm eingebunden. Der Quelltext liegt in [`src/rekickit.s`](src/rekickit.s). Der Lader arbeitet in vier Stufen:

1. **Kopie ins Chip RAM:** Er fordert Chip RAM für seinen zweiten Teil (`COLDCODE`) und das Kickstart-Image an und kopiert beides dorthin. Nach einem Reset sind sie dort über den Coldstart-Vektor erreichbar.
2. **Supervisor-Modus:** Er schaltet Interrupts und DMA ab, setzt den ColdCapture-Zeiger der Exec-Basis auf die Kopie im Chip RAM, berechnet die Exec-Prüfsumme neu und startet einen ColdReboot.
3. **Reset:** Das laufende Kickstart (bei mir das 3.1-ROM) ruft `COLDCODE` über ColdCapture einmal auf, weil es den Zeiger auf null zurücksetzt.
4. **Start des neuen Kickstart:** `COLDCODE` löscht die Adressen `$0` und `$4`, damit eine neue Exec-Struktur aufgebaut wird, und schaltet Interrupts, DMA und Caches ab. Es setzt das VBR auf null, kopiert das 512-KB-Kickstart nach `$07F80000`, löscht alle Register, setzt die Hintergrundfarbe und springt nach `$07F800D2`. Der Quelltext nennt `$00F800D2` als entsprechende Adresse im ROM, zum Debuggen.

Meine Kommentare im Quelltext sagen, dass das Original-ROM beim Aufruf des Werkzeugs den Controller bereits konfiguriert hat und der Onboard-Speicher dann wie Slow RAM ansprechbar ist. Ich hatte außerdem überlegt, ein paar Performance-Hacks direkt in den Lader einzubauen, und der Kommentar zur Ramsey-Einrichtung vor dem Start bezieht sich darauf.

Das Kickstart-Image trägt die Änderungen an `romboot`, `expansion.library` und `exec.library`. `exec.library` und `expansion.library` passe ich von Hand an. Solche Kickstart-Versionen erstelle ich mit den Werkzeugen romsplit und Remus von Doobrey, und den Ordner dafür habe ich spaßhalber „Kickfactory“ (Kickstart-Fabrik) genannt. Das in den Lader eingebundene Image heißt `USBKICK`. Es basiert auf den OS-3.9-Updates und den Boing-Bag-Updates und enthält `romboot` mit dem Boing Ball. In dieser Version fehlt `scsi.device` (trotz des Namens der IDE-Treiber), und das System bootet von einem USB-Stick. Die Änderungen der Testversion von 2013, aus meinem ersten Beitrag im Entwicklungsthread:

- **`romboot`:** der bekannte blaue Bootscreen, Version von 40.1 auf 41.0 geändert, damit sich die Version abfragen lässt.
- **`expansion.library`:** Die Erkennung des Onboard-Speichers wurde von `$07000000`–`$08000000` (16 MB) auf `$07000000`–`$07F00000` (15 MB) geändert.
- **`exec.library`:** Der Copyright-Text lautet jetzt „2013 .. Experimental Release“. Der ROMTAG-Scan wurde von `$00F80000`–`$01000000` auf `$07F80000`–`$08000000` geändert. Die Reset-Routine wurde von `$01000000` auf `$08000000` geändert, damals nur für den Soft-Reset. Die Slowmem-Erkennung dient zur Einbindung des 1 MB bei `$07F00000`–`$08000000`, weil `SetPatch` offenbar einen Memlist-Eintrag für den Bereich braucht, wenn das Kickstart bei `$07F80000` liegt.

Das Kickstart liegt damit in den oberen 512 KB des Fast RAM auf dem Mainboard, `$07F80000`–`$08000000`.

Mein USB-Boot-Stick startet es am Anfang seiner Startup-Sequence: Es fragt die Version von `strap` ab, und bei Version 41 ruft es `ReKickIt` auf. Dadurch ist das gesamte Chip RAM zugänglich, und alle Vektoren liegen im Fast RAM.

### Funktionen

- Führt ein Kickstart aus dem Fast RAM des A4000-Mainboards aus (`$07F80000`–`$08000000`)
- Braucht weder MMU noch MapROM-Funktion
- Startet auf jedem A4000 mit mindestens 1 MB Fast RAM auf dem Mainboard
- Aufruf von der CLI
- Geändertes `romboot` mit blauem Bootscreen und Boing Ball
- Macht das gesamte Chip RAM zugänglich und legt die Vektoren ins Fast RAM (mit der oben gezeigten Startup-Sequence)

### Voraussetzungen

- Amiga 4000 mit mindestens 1 MB Fast RAM auf dem Mainboard (`$07000000`–`$08000000`)
- CPU: beliebig, eine EC030 mit 25 MHz genügt, keine MMU nötig
- Ein laufendes System mit dem ROM-Kickstart (bei mir 3.1), von dem aus der Lader aufgerufen wird
- Genug freies Chip RAM für den Lader und das 512-KB-Kickstart-Image
- Eine Möglichkeit, ein System zu booten: Dem Kickstart-Image fehlt `scsi.device` (der IDE-Treiber), deshalb bootet das System von einem USB-Stick oder von einer Festplatte an einem anderen Controller
- Alternativ UAE in einer solchen Konfiguration (Notlösung)

### Installation und Verwendung

ReKickIt hat keine öffentliche Veröffentlichung. Die interne Entwicklungsversion `REKICKIT.PDF` vom 2013-07-03 ist ein umbenanntes Programm, und die Endung `.PDF` musste nach dem Download entfernt werden. Das Programm wird von der CLI aus aufgerufen. <!-- TODO: Genaue Schritte (welche Datei, welches Kickstart, Aufruf, Optionen)? -->

### Bekannte Einschränkungen

- Es ist nicht eigenständig. Das Kickstart-Image ist in das Programm eingebunden, und das Kickfile muss für `$07F80000` kompiliert sein.
- `exec.library` und `expansion.library` passe ich noch von Hand an. Eine automatische Anpassung beim Laden gibt es noch nicht.
- Die Testversion von 2013 hatte kein `scsi.device` und kannte nur den Soft-Reset.
- Noch nicht umgesetzt: ein Eintrag (FakeMem oder `AllocAbs`), der den Bereich als belegt kennzeichnet, und ein eigenständiges Werkzeug ohne eingebundenes Kickstart. 2013 hatte ich außerdem eine Spiegelung des Firmware-Bereichs `$00F00000`–`$00F80000` nach `$07F00000` geplant, damit sich 060-Bootcode testen lässt, ohne eine Karte wie die MK2 zu flashen. <!-- TODO: Status der Firmware-Spiegelung und der Hard-Reset-Unterstützung klären. -->
- Getestete Systeme: Amiga 4000 und WinUAE. Die Version `TESTROMS.LHA` wurde auf echter Hardware getestet. AMike wollte auf seinem A4000 testen, es sind aber keine Ergebnisse bekannt. Weitere Konfigurationen sind nicht dokumentiert.

### Versionsgeschichte

| Version | Datum | Beschreibung |
|---------|-------|--------------|
| keine Nummer angegeben | 2013-03-23 | Lader-Quelltext `rekickit.s` (Datum im Quelltext-Kopf) |
| keine Nummer angegeben | 2013-03-24 | Erste Testversion `RKI.LHA` (293,8 KB), kein `scsi.device` |
| keine Nummer angegeben | 2013-04-16 | Neue Version `REKICKIT.zip` (290,4 KB); Unterschiede zu `RKI.LHA` sind nicht mehr dokumentiert |
| keine Nummer angegeben | 2013-07-03 | `REKICKIT.PDF` (512,4 KB, umbenanntes Programm), `romboot` 43.2 „drm_blue_edition“, Aufruf von der CLI |
| keine Nummer angegeben | 2013-07-21 | `TESTROMS.LHA` (588,5 KB) mit `romboot` 43.2 (SD-Karte, Test auf echter Hardware) und 43.3 (Disk-Optik, final) |

Alle Versionen sind interne Entwicklungsversionen, nie veröffentlicht.

---

## Gallery / Galerie

### Screenshots

![romboot boot screen with Boing Ball, "3.9 ROM (Kickstart Version 45.60)", "Experimental Release" / romboot-Bootscreen mit Boing Ball, „3.9 ROM (Kickstart Version 45.60)“, „Experimental Release“](images/romboot43_2.png)

*ReKickIt boot screen in WinUAE / ReKickIt-Bootscreen in WinUAE*

### Photos / Fotos

<!-- TODO (optional): Foto eines echten A4000 mit dem ReKickIt-Bootscreen. Bisher existiert keines. -->

---

## Downloads

| File / Datei | Version | Date / Datum | Source / Quelle |
|---|---|---|---|
| [`rekickit.s`](src/rekickit.s) | – | 2013-03 | Loader source (assembler, ISO-8859-1) / Quelltext des Laders (Assembler, ISO-8859-1), this archive / dieses Archiv |

The Kickstart image `USBKICK` and the internal development versions are not part of this archive, because Kickstarts are subject to copyright. / Das Kickstart-Image `USBKICK` und die internen Entwicklungsversionen sind nicht Teil dieses Archivs, weil Kickstarts dem Urheberrecht unterliegen.

<details>
<summary>Source code / Quelltext: rekickit.s (loader / Lader)</summary>

```asm
;	------------------------------------------	
;	KICKSTART MAPPER FOR A4000 ONBOARD FASTMEM	
;	 REQUIRES KICKFILE COMPILED FOR $07F80000 	
;	------------------------------------------	
;		(R)atte		23/03/2013		
;							
; ------------------------------------------------------
; 1.stufe = chipmem anfordern und ab COLDCODE bis ENDE  
;           alles ins chipmem kopieren                  
;           dort sind die daten nach einem reset        
;           bereits über den COLDSTART-VEKTOR           
;           erreichbar                                  
; ------------------------------------------------------
; 2.stufe = SUPERCODE wird im supervisor ausgeführt     
;           deaktivierung von interrupts und dma        
;           setzt den COLDCAPTURE-Zeiger auf die        
;           COLDCODE-Kopie im ChipMem                   
; ------------------------------------------------------
; 3.stufe = RESET und aufruf von COLDCODE mittels       
;           COLDCAPTURE, der Zeiger wird vom laufenden  
;           kickstart (3.1ROM) automatisch auf NULL     
;           zurückgebogen ... einmaliger aufruf         
; ------------------------------------------------------
; 4.stufe = wieder alles mögliche abschalten und        
;           möglichst jungfräulich ins neue kickstart   
;           einsteigen .. eventuell noch ramsey-zeugs   
;           vorschalten, wobei zum aufruf unseres       
;           tools, das org. rom den controller bereits  
;           configuriert hat und das onboardmem wie     
;           slowmem "eigentlich" ansprechbar ist ...    
; ------------------------------------------------------


	INCLUDE	"HD2:PCC/DISKETTE/ALL_RADEON.I"

START:
	move.l	4,a6					; execbase		
	moveq	#0,d0					; we have some selfmod.	
	moveq	#-1,d1					; code, better disable	
	jsr	_LVOCacheControl(a6)			; and flush cpu-caches	
	move.l	#KICKEND-COLDCODE,d0			; size coldcode+kick	
	moveq	#$02,d1					; MEMF_CHIP		
	jsr	_LVOAllocMem(a6)			; xx bytes + 512KB	
	tst.l	d0
	bne	COLDCOPY				; this time enough	
	moveq	#-1,d0					; error -> exit		
	rts						; add some cpu code	

COLDCOPY:
	move.l	#KICKFILE-COLDCODE,d1			; COLDCODE-size added	
	add.l	d0,d1					; to chipmem-pointer =	
	lea	KICKIMG,a4				; pointer to chipkick	
	move.l	d1,(a4)					; store pointer in code	

	move.l	d0,a4					; chipmem-pointer for	
	move.l	d0,a1					; ColdCapture & CopyDest
	lea	COLDCODE,a0				; CopySrc, our chipstuff

	move.l	#KICKEND-COLDCODE,d0			; a0=src,a1=dest,d0=size
	jsr	_LVOCopyMem(a6)				; copy code and kick	

	jsr	_LVOForbid(a6)				; disable as much as	
	jsr	_LVODisable(a6)				; possible and start	
	lea	SUPERCODE,a5				; our code in 		
	jsr	_LVOSupervisor(a6)			; supervisor-mode	
	even

SUPERCODE:
	or.w	#$0700,sr				; disable		
	bset	#1,$bfe001				; toggle power-led off	
	lea	$dff000,a0				; custom-reg		
	moveq	#0,d0					; clear d0		
	move.w	#$7fff,d1				; disable:		
	move.w	d1,$09a(a0)				; interrupts		
	move.w	d1,$096(a0)				; dma			
	move.w	d0,$110(a0)				; bitplane data		
	move.w	d0,$180(a0)				; background color	
	sub.l	a0,a0					; clear	a0		
	movec	a0,vbr					; set VBR to zero	
SETCOLDCAPTURE:
	move.l	a4,$2a(a6)				; ColdCapture		
	clr.w	$52(a6)					; CheckSum		
	lea	$22(a6),a0				; SoftVer		
	moveq	#24,d0					; (ChkSum-SoftVer)/2	
	clr.l	d1
SUM:
	add.w	(a0)+,d1				; calc checksum		
	dbf	d0,SUM					; for valid entry	
	not.w	d1					; the next reset	
	move.w	d1,$52(a6)				; starts our code	

	jsr	_LVOColdReboot(a6)			; COLDREBOOT -> COLDCODE

; ------------------------------------------------------------------------------
; 				RESET -> COLDSTART				
; ------------------------------------------------------------------------------

COLDCODE:
	clr.l	$0					; we want a new exec	
	clr.l	$4					; structure		
	or.w	#$0700,sr				; disable		
	bset	#1,$bfe001				; toggle power-led off	
	lea	$dff000,a0				; custom-reg		
	moveq	#0,d0					; clear d0		
	move.w	#$7fff,d1				; disable:		
	move.w	d1,$09a(a0)				; interrupts		
	move.w	d1,$096(a0)				; dma			
	move.w	d0,$110(a0)				; bitplane data		
	move.w	d0,$180(a0)				; background color	
	sub.l	a0,a0					; clear	a0		
	movec	a0,vbr					; set VBR to zero	
	move.l	#$00000a0a,d0				; turn off caches	
	movec	d0,cacr					; flush caches		
	move.l	#($80000/16)-1,d0			; kicksize (512kb)	
	move.l	#$07f80000,a0				; kickdestination	
	dc.w	$43f9					; ----------------------
KICKIMG:						; lea KICKFILE,a1/source
	dc.l	$00000000				; ----------------------
COPYLOOP:
	move.l	(a1)+,(a0)+				; copy longword 1	
	move.l	(a1)+,(a0)+				; copy longword 2	
	move.l	(a1)+,(a0)+				; copy longword 3	
	move.l	(a1)+,(a0)+				; copy longword 4	
	dbra	d0,COPYLOOP				; continue		
REGCLEAR:
	clr.l	d7
	clr.l	d6
	clr.l	d5
	clr.l	d4
	clr.l	d3
	clr.l	d2
	clr.l	d1
	clr.l	d0
	move.l	d0,a0
	move.l	d1,a1
	move.l	d2,a2
	move.l	d3,a3
	move.l	d4,a4
	move.l	d5,a5
	move.l	d6,a6
	move.l	d7,a7
										
;wait1:
;	move.w	#$0f00,$dff180
;	btst	#6,$bfe001
;	beq	wait2
;	move.w	#$00f0,$dff180
;	bra	wait1
;wait2:							; alive-colorflash...	
;	move.w	#$00f0,$dff180
;	btst	#6,$bfe001
;	bne	go
;	move.w	#$000f,$dff180
;	bra	wait2
;go:
	move.w	#$0088,$dff180
										

;	lea	$07f800d0,a0
;	cnop	0,4
;	reset
;	jmp	(a0)

;	even

	jmp	$07f800d2				; 00f800d2 for debug	
	
KICKFILE:
	INCBIN	"HD2:KICKFACTORY/USBKICK"
KICKEND:
```

</details>

<!-- Der Quelltext ist frei verwendbar (Angabe des Autors). Die Datei liegt im Original (ISO-8859-1) unter src/rekickit.s, der Block oben ist nach UTF-8 umgewandelt. -->

---

## References / Quellen

- Development discussion "REKICKIT - A4000" on a1k.org, started by me on 2013-03-24, 27 posts until 2015-05-25 (internal development documentation, not a release thread) / Entwicklerdiskussion „REKICKIT - A4000“ auf a1k.org, von mir begonnen am 2013-03-24, 27 Beiträge bis 2015-05-25 (interne Entwicklungsdokumentation, kein Release-Thread)
- [OneShoot](../oneshoot/) (2009), indirect predecessor / indirekter Vorgänger

<!-- TODO (optional): Archivierung der ursprünglichen Entwicklerdiskussion prüfen. Kein Link angegeben, weil der Thread kein öffentlicher Release-Thread war. -->

---

## Notes / Hinweise

**EN:** Thanks to Scrat, boing4000 (R.I.P.), halbvier, echo and AMike for their feedback on the boot screen and for their questions in the development thread. Thanks to Doobrey for the tools romsplit and Remus. Kickstarts are subject to copyright.

**DE:** Dank an Scrat, boing4000 (R.I.P.), halbvier, echo und AMike für das Feedback zum Bootscreen und die Fragen im Entwicklungsthread. Dank an Doobrey für die Werkzeuge romsplit und Remus. Kickstarts unterliegen dem Urheberrecht.


---

<sub>Project page last updated / Seite zuletzt aktualisiert: 2026-12-13</sub>
