# Kickstart 3.9 / Custom Kickstart ROMs with AmigaOS 3.9 and BoingBag modules

> **EN:** Kickstart 3.9 is a self-built Kickstart ROM for classic Amigas. It combines the Kickstart 3.1 ROM with modules from AmigaOS 3.9 and its BoingBag updates, so that the updates are active from power-on. A 68000 version for the Amiga 1000 (TwinKick 3.9) belongs to the project.
>
> **DE:** Kickstart 3.9 ist ein selbst gebautes Kickstart-ROM für klassische Amigas. Es verbindet das Kickstart-3.1-ROM mit Modulen aus AmigaOS 3.9 und dessen BoingBag-Updates, sodass die Updates schon ab dem Einschalten aktiv sind. Zum Projekt gehört eine 68000-Version für den Amiga 1000 (TwinKick 3.9).

## Release Information / Eckdaten

| | |
|---|---|
| **Project start / Projektbeginn** | ca. 2006-03 / 2006-04 |
| **First release / Erste Veröffentlichung** | ca. 2006-04 (closed beta test, never released publicly / geschlossener Betatest, nie öffentlich veröffentlicht) |
| **Latest version / Aktuelle Version** | TwinKick 3.9 V45.59 Beta rc2 (2006-05-21); a later internal version 45.60 was never published / eine spätere interne Version 45.60 wurde nie veröffentlicht |
| **Platform / Plattform** | Amiga 1000 (TwinKick 3.9, 68000), Amiga 500/600/2000, Amiga 3000, Amiga 1200, Amiga 4000/4000T, Phoenix; AmigaOS 3.9 |
| **Type / Art** | Software (custom ROM) + Guide / Anleitung |
| **Status** | Completed / Abgeschlossen |
| **Distribution / Verbreitung** | Story, tutorials and test reports only; no ROM files / nur Geschichte, Anleitungen und Testberichte; keine ROM-Dateien |
| **License / Lizenz** | Closed Source; Kickstart and AmigaOS 3.9 remain the property of their owners / Kickstart und AmigaOS 3.9 bleiben Eigentum ihrer Rechteinhaber |
| **Related projects / Verwandte Projekte** | [TwinKick](../twinkick/) · [icon.library 45.5](../icon/) · [romboot.library](../romboot/) · [KickWork](../kickwork/) · [ReKickIt](../rekickit/) · [OneShoot](../oneshoot/) |

---

## English

### Overview

Kickstart 3.9 is not an official Commodore or Amiga Inc. product. It is a Kickstart ROM image that I built from the Kickstart 3.1 ROM, the ROM modules of AmigaOS 3.9 with the BoingBag 2 update, and later fixes made by hobby programmers (unofficial BoingBag 3 patches). The result is a ROM that already contains the newer system routines when the computer starts.

The ROM images were made for several machines (Amiga 500 to 2000, 3000, 1200, 4000 and 4000T, and the Phoenix board). The most special version is TwinKick 3.9 for the Amiga 1000: the first Kickstart 3.9 that booted on a plain 68000.

### Why it was made

The question was: can the updates of AmigaOS 3.9 live in the Kickstart ROM itself, even on a 68000 machine like the Amiga 1000? There were two goals. First, fewer reboots and less work for `SetPatch`, which installs the ROM update at start-up. Second, important updates, for example support for hard disks larger than 4 GB, should be there from the very first moment after power-on.

The project is a proof of concept. In the end we only wanted to show that a Kickstart 3.9 is possible. It was never meant as a product. I did not distribute ROM files. The tools used (Remus and RomSplit) are public, so people in the community continued to build their own custom ROMs, long after our tests.

It differs from [TwinKick](../twinkick/), which is the dual-Kickstart environment for the Amiga 1000, and from the other Kickstart projects listed under "Related projects". They deal with other questions: how to boot or load a Kickstart. Kickstart 3.9 deals with what is inside the ROM.

### Background

The last official update of AmigaOS 3.9 was BoingBag 2 in 2002. Its system routines are not part of the Kickstart ROM. `SetPatch` loads them at every start and needs a reboot for it. The old routines in the ROM manage hard disks only up to 4 GB. The Amiga 1000 has only 2 MB of Fast RAM in my configuration, so every byte of RAM counts, and loading a ROM update into RAM costs memory.

The work took place in the A1K forum (a1k.org). The forum had grown out of the community around the Phoenix board in 2004 and was a place where such experiments could be tried and discussed together.

### Project History

**March/April 2006.** Before the testing phase there were only thoughts and the idea to bring the BoingBag updates into the Amiga 1000 TwinKick. A prerequisite was a version of `icon.library` that runs on a 68000. Without it, no 68000 version of Kickstart 3.9 (TwinKick 3.9) would be possible. This is why I started together with Doobrey the `icon.library` project, which led to version 45.5 (23 April 2006), the key piece for the success of the project.

**Late April 2006.** The first ROM images for several machines went into a closed beta test with community members. They were tried with the soft-kicker BlizKick on accelerator cards with MapROM, in emulation, and a little later with burned EPROMs. A test disk with a mini Workbench and SysInfo was part of the package. The test reports are summarised below.

**Beginning of May 2006.** A set of beta ROMs (called Beta 6) existed for the Amiga 500 to 2000, 1200, 3000, 4000 and 4000T.

**15 May 2006.** The first Amiga 1000 with a plain 68000 and 2 MB of Fast RAM booted Kickstart 3.9. For TwinKick the ROM lies at a different address, but the `exec.library` contained fixed addresses that search for the ROM tags at `$F8xxxx`. I patched these two addresses. This ROM was also the first one to contain `FileSystem` 45.15 instead of 45.14.

**21 May 2006.** TwinKick 3.9 V45.59 Beta rc2 followed with a new boot screen. The video of the first successful boot on a 68000 system (TwinKick 3.9 V45.59 Beta) is by me. Amiga Inc. objected to the project in 2006; the objections later turned out to be unfounded.

**Later.** We made an internal version 45.60 at some point; it was never published. Because Remus and RomSplit are public tools, people in the community never stopped creating their own custom ROMs with them. In the end we had shown that a Kickstart 3.9 is possible.

### Technical Description

The ROM is assembled from single modules, with the tools Remus and RomSplit by Doobrey.

1. **Splitting.** RomSplit splits the Kickstart 3.1 ROM into its modules (file system, graphics, input devices, memory management and so on) and also unpacks the ROM update file of AmigaOS 3.9 (BoingBag 2).
2. **Replacing.** In Remus, the left side holds the modules for the new ROM, the right side the available modules. First all modules of Kickstart 3.1 are moved to the left, which would result in an unchanged Kickstart 3.1. Then the old modules are replaced by the newer ones from the OS 3.9 update, and later by the unofficial BoingBag 3 fixes.
3. **Making room.** The `workbench.library` is removed from the ROM completely to save space and is replaced by wbfind 40.1. The workbench.library has to be on the disk in `LIBS:` instead.
4. **Compiling.** Remus creates one ROM file from the modules. It can be burned to EPROMs or loaded with a soft-kicker. The ROM update file of OS 3.9 must be disabled (rename it in `Devs:`), because otherwise `SetPatch` tries to install the updates again on the new ROM.

My own changes to the modules are:

- adaptations of the `exec.library` (the ROM shows 45.20 instead of 45.xx in the About window),
- adaptations of the `expansion.library`,
- `icon.library` 45.5 (23 April 2006), the key piece of the project and the first version that runs from the ROM on a 68000 (45.1 to 45.3 crash in the ROM, 45.4 needs a 68020 or better),
- for the A3000 version, the DeciGEL patch: it carries the code from the end of the A3000 ROM into the 3.9 ROM. This code emulates the `MOVE SR,<ea>` instruction, which only exists on the 68000, on the 68010 to 68060.

<details>
<summary>Module list of the A1200 test ROM (2006)</summary>

`exec` 45.20, `expansion` 40.2, `romboot` 40.1, `graphics.library` 40.24, `dos.library` 40.3, `filesystem` 45.14, `console.device` 44.10, `layers.library` 40.1, `scsi.device` 43.43, `con-handler` 40.2, `input` 40.1, `audio.device` 37.10, `card.resource` 40.4, `utility.library` 40.1, `battclock.resource` 39.3, `carddisk.resource` 40.1, `ramlib` 40.2, `ramdrive` 39.35, `cia.resource` 39.1, `misc.resource` 37.1, `wbtask` 39.1, `potgo.resource` 37.4, `filesystem.resource` 45.10, `disk.resource` 37.2, `mathffp.library` 40.1, `timer.device` 39.4, `mathieeesingbas.lib` 40.4, `keymap.library` 40.4, `bootmenu` 44.7, `trackdisk.device` 40.1, `icon.library` 45.5, `ram-handler` 44.24, `shell` 45.12, `intuition.library` 40.85, `gadtools.library` 40.4, `wbfind` 40.1, `battmem.resource` 39.2

</details>

### Features

- Kickstart ROM with the routines of AmigaOS 3.9 and BoingBag 2, partly with newer unofficial fixes
- Support for hard disks larger than 4 GB from power-on
- Less work for `SetPatch`, fewer reboots
- Versions for several Amiga models and for the Phoenix board
- 68000 version for the Amiga 1000 (TwinKick 3.9) with a custom boot screen

### Requirements

- The original Kickstart 3.1 ROM of the machine and the AmigaOS 3.9 CD including BoingBag 2
- Remus and RomSplit by Doobrey
- To test without burning: an accelerator card with MapROM and a soft-kicker such as BlizKick, or an EPROM programmer for burning
- For the 68000: `workbench.library` 45.127, the original BoingBag 2 version, which also runs on a 68000 (45.130 needs a 68020 or better; I did not test 45.131 on a 68000)

### Installation and Usage

This page documents the project. There is no download of ROM files. The steps below are a short summary of the method. For details use the tutorials of the tools.

1. Save the Kickstart 3.1 ROM of your own machine and split it with RomSplit.
2. Unpack the ROM update of the OS 3.9 CD (BoingBag 2).
3. Build the new ROM in Remus as described above. Keep the order of the modules.
4. Test first with a test disk, before you boot the hard disk. Start the soft-kicker before `SetPatch` in the Startup-Sequence.
5. Disable the ROM update file in `Devs:`, and put `workbench.library` and the new `icon.library` on the disk.

As always, there is no liability for damage to your hardware or your data. Burning ROMs and swapping chips is done at your own risk.

### Known Limitations

- The `workbench.library` is not in the ROM and has to be on the hard disk.
- A soft-kick with BlizKick needs a card with MapROM. Cards without it (reported for example for an Apollo and an SX32 Pro) need another soft-kicker.
- Reported problems in 2006: no result with BlizKick on an Amiga 2000 with a Blizzard 2060, no picture with an ACA630 (but with a MTec 630), and no start with an Apollo 1260 above 80 MHz. The Amiga 600 was not tested at the time.
- Workbench 3.9 is made for the 68020 and better. For the 68000, CLI commands like `MakeDir` and `IPrefs` had to be replaced by their 3.1 versions. A complete 68000 Workbench 3.9 was left to others.
- `workbench.library` 45.130 produces wrong text colours.
- Some systems with old system partitions crash if `SetPatch` tries to install the BoingBag 2 ROM update again.

### Version History

| Version | Date | Notes |
|---------|------|-------|
| `icon.library` 45.4 | 2006-03/04 | Prerequisite for a 68000 version, runs from the ROM on a 68020 and better |
| `icon.library` 45.5 | 2006-04-23 | Key piece of the project, runs from the ROM on a 68000 |
| Beta 6 (ROM set) | 2006-05 | A500 to A2000, A1200, A3000, A4000, A4000T |
| TwinKick 3.9 | 2006-05-15 | First boot of Kickstart 3.9 on an Amiga 1000 with a 68000, `FileSystem` 45.15 |
| TwinKick 3.9 V45.59 Beta rc2 | 2006-05-21 | New boot screen |
| 45.60 | *unknown* | Internal development version, never published |

---

## Deutsch

### Übersicht

Kickstart 3.9 ist kein offizielles Produkt von Commodore oder Amiga Inc. Es ist ein Kickstart-ROM-Image, das ich aus dem Kickstart-3.1-ROM, den ROM-Modulen von AmigaOS 3.9 mit dem Update BoingBag 2 und späteren Fehlerkorrekturen von Hobbyprogrammierern (inoffizielle BoingBag-3-Patches) gebaut habe. Das Ergebnis ist ein ROM, das die neueren Systemroutinen schon beim Start des Rechners enthält.

Die ROM-Images entstanden für mehrere Rechner (Amiga 500 bis 2000, 3000, 1200, 4000 und 4000T sowie das Phoenix-Board). Die besondere Version ist TwinKick 3.9 für den Amiga 1000: das erste Kickstart 3.9, das auf einem einfachen 68000 gebootet hat.

### Warum es entstand

Die Frage war: Können die Updates von AmigaOS 3.9 im Kickstart-ROM selbst leben, sogar auf einem 68000-Rechner wie dem Amiga 1000? Es gab zwei Ziele. Erstens weniger Neustarts und weniger Arbeit für `SetPatch`, das das ROM-Update beim Start einspielt. Zweitens sollten wichtige Updates, zum Beispiel die Unterstützung von Festplatten über 4 GB, schon ab dem ersten Moment nach dem Einschalten da sein.

Das Projekt ist ein Machbarkeitsnachweis. Wir wollten am Ende nur zeigen, dass ein Kickstart 3.9 möglich ist. Ein Produkt sollte es nie werden. Ich habe keine ROM-Dateien verteilt. Die verwendeten Werkzeuge (Remus und RomSplit) sind öffentlich, deshalb haben Leute in der Community noch lange nach unseren Tests weiter eigene Custom-ROMs gebaut.

Es unterscheidet sich von [TwinKick](../twinkick/), der Dual-Kickstart-Umgebung für den Amiga 1000, und von den anderen Kickstart-Projekten unter „Verwandte Projekte“. Diese beantworten andere Fragen: wie man ein Kickstart bootet oder lädt. Kickstart 3.9 beschäftigt sich damit, was im ROM steckt.

### Hintergrund

Das letzte offizielle Update von AmigaOS 3.9 war BoingBag 2 im Jahr 2002. Seine Systemroutinen sind nicht Teil des Kickstart-ROMs. `SetPatch` lädt sie bei jedem Start und braucht dafür einen Neustart. Die alten Routinen im ROM verwalten Festplatten nur bis 4 GB. Der Amiga 1000 hat in meiner Konfiguration nur 2 MB Fast RAM, jedes Byte zählt also, und ein ROM-Update im RAM kostet Speicher.

Die Arbeit fand im A1K-Forum (a1k.org) statt. Das Forum war 2004 aus der Community rund um das Phoenix-Board entstanden und bot den Raum, solche Experimente gemeinsam auszuprobieren und zu besprechen.

### Projektgeschichte

**März/April 2006.** Vor der Testphase gab es nur Überlegungen und die Idee, die BoingBags in den Amiga-1000-TwinKick zu integrieren. Voraussetzung war eine `icon.library`, die auf einem 68000 läuft. Ohne sie wäre keine 68000-Version von Kickstart 3.9 (TwinKick 3.9) möglich gewesen. Deshalb habe ich zusammen mit Doobrey das Projekt `icon.library` begonnen, aus dem die Version 45.5 (23. April 2006) wurde, das Kernstück für den Erfolg des Projekts.

**Ende April 2006.** Die ersten ROM-Images für mehrere Rechner gingen in einen geschlossenen Betatest mit Mitgliedern der Community. Sie wurden mit dem Softkicker BlizKick auf Turbokarten mit MapROM, in der Emulation und etwas später mit gebrannten EPROMs ausprobiert. Eine Testdiskette mit Mini-Workbench und SysInfo gehörte dazu. Die Testberichte fasse ich unten zusammen.

**Anfang Mai 2006.** Ein Satz Beta-ROMs (Beta 6 genannt) lag für Amiga 500 bis 2000, 1200, 3000, 4000 und 4000T vor.

**15. Mai 2006.** Der erste Amiga 1000 mit einfachem 68000 und 2 MB Fast RAM bootete Kickstart 3.9. Bei TwinKick liegt das ROM an einer anderen Adresse, die `exec.library` enthielt aber feste Adressen, die nach den ROM-Tags ab `$F8xxxx` suchen. Diese zwei Adressen habe ich umgepatcht. Dieses ROM war auch das erste mit `FileSystem` 45.15 statt 45.14.

**21. Mai 2006.** Es folgte TwinKick 3.9 V45.59 Beta rc2 mit einem neuen Bootbild. Das Video vom ersten erfolgreichen Boot auf einem 68000-System (TwinKick 3.9 V45.59 Beta) ist von mir. Amiga Inc. beanstandete das Projekt 2006; die Beanstandungen stellten sich später als haltlos heraus.

**Später.** Irgendwann entstand eine interne Version 45.60; sie wurde nie veröffentlicht. Weil Remus und RomSplit öffentliche Werkzeuge sind, haben Leute in der Community nie aufgehört, damit eigene Custom-ROMs zu gestalten. Am Ende hatten wir gezeigt, dass ein Kickstart 3.9 möglich ist.

### Technische Beschreibung

Das ROM wird aus einzelnen Modulen zusammengesetzt, mit den Werkzeugen Remus und RomSplit von Doobrey.

1. **Zerlegen.** RomSplit zerlegt das Kickstart-3.1-ROM in seine Module (Dateisystem, Grafik, Eingabegeräte, Speicherverwaltung und so weiter) und packt außerdem die ROM-Update-Datei von AmigaOS 3.9 (BoingBag 2) aus.
2. **Ersetzen.** In Remus liegen links die Module für das neue ROM, rechts die verfügbaren Module. Zuerst werden alle Module von Kickstart 3.1 nach links geschoben, das ergäbe ein unverändertes Kickstart 3.1. Dann werden die alten Module durch die neueren aus dem OS-3.9-Update ersetzt, später durch die inoffiziellen BoingBag-3-Korrekturen.
3. **Platz schaffen.** Die `workbench.library` wird komplett aus dem ROM entfernt, um Platz zu sparen und durch wbfind 40.1 ersetzt. Die workbench.library muss stattdessen auf der Platte in `LIBS:` liegen.
4. **Kompilieren.** Remus erzeugt aus den Modulen eine ROM-Datei. Sie lässt sich auf EPROMs brennen oder mit einem Softkicker laden. Die ROM-Update-Datei von OS 3.9 muss deaktiviert sein (in `Devs:` umbenennen), sonst versucht `SetPatch`, die Updates auf dem neuen ROM noch einmal einzuspielen.

Meine eigenen Änderungen an den Modulen sind:

- Anpassungen der `exec.library` (das ROM zeigt im About-Fenster 45.20 statt 45.xx),
- Anpassungen der `expansion.library`,
- `icon.library` 45.5 (23. April 2006), das Kernstück des Projekts und die erste Version, die auf einem 68000 aus dem ROM läuft (45.1 bis 45.3 stürzen im ROM ab, 45.4 braucht einen 68020 oder besser),
- für die A3000-Version der DeciGEL-Patch: Er übernimmt den Code vom Ende der A3000-ROMs ins 3.9-ROM. Dieser Code emuliert den Befehl `MOVE SR,<ea>`, den es nur auf dem 68000 gibt, auf dem 68010 bis 68060.

<details>
<summary>Modulliste des A1200-Test-ROMs (2006)</summary>

`exec` 45.20, `expansion` 40.2, `romboot` 40.1, `graphics.library` 40.24, `dos.library` 40.3, `filesystem` 45.14, `console.device` 44.10, `layers.library` 40.1, `scsi.device` 43.43, `con-handler` 40.2, `input` 40.1, `audio.device` 37.10, `card.resource` 40.4, `utility.library` 40.1, `battclock.resource` 39.3, `carddisk.resource` 40.1, `ramlib` 40.2, `ramdrive` 39.35, `cia.resource` 39.1, `misc.resource` 37.1, `wbtask` 39.1, `potgo.resource` 37.4, `filesystem.resource` 45.10, `disk.resource` 37.2, `mathffp.library` 40.1, `timer.device` 39.4, `mathieeesingbas.lib` 40.4, `keymap.library` 40.4, `bootmenu` 44.7, `trackdisk.device` 40.1, `icon.library` 45.5, `ram-handler` 44.24, `shell` 45.12, `intuition.library` 40.85, `gadtools.library` 40.4, `wbfind` 40.1, `battmem.resource` 39.2

</details>

### Funktionen

- Kickstart-ROM mit den Routinen von AmigaOS 3.9 und BoingBag 2, teils mit neueren inoffiziellen Korrekturen
- Unterstützung von Festplatten über 4 GB ab dem Einschalten
- Weniger Arbeit für `SetPatch`, weniger Neustarts
- Versionen für mehrere Amiga-Modelle und für das Phoenix-Board
- 68000-Version für den Amiga 1000 (TwinKick 3.9) mit eigenem Bootbild

### Voraussetzungen

- Das originale Kickstart-3.1-ROM des Rechners und die AmigaOS-3.9-CD samt BoingBag 2
- Remus und RomSplit von Doobrey
- Zum Testen ohne Brennen: eine Turbokarte mit MapROM und ein Softkicker wie BlizKick, zum Brennen ein EPROM-Brenner
- Für den 68000: `workbench.library` 45.127, die originale Version von BoingBag 2, die auch auf einem 68000 läuft (45.130 braucht einen 68020 oder besser; 45.131 habe ich auf dem 68000 nicht getestet)

### Installation und Verwendung

Diese Seite dokumentiert das Projekt. Es gibt keinen Download von ROM-Dateien. Die folgenden Schritte fassen das Verfahren kurz zusammen. Für Einzelheiten gelten die Anleitungen der Werkzeuge.

1. Das Kickstart-3.1-ROM des eigenen Rechners sichern und mit RomSplit zerlegen.
2. Das ROM-Update der OS-3.9-CD (BoingBag 2) auspacken.
3. Das neue ROM wie oben beschrieben in Remus zusammenstellen. Die Reihenfolge der Module beibehalten.
4. Zuerst mit einer Testdiskette testen, bevor die Festplatte gebootet wird. Den Softkicker in der Startup-Sequence vor `SetPatch` starten.
5. Die ROM-Update-Datei in `Devs:` deaktivieren, `workbench.library` und die neue `icon.library` auf die Platte legen.

Wie immer gibt es keine Haftung für Schäden an Hardware oder Daten. Das Brennen von ROMs und der Chip-Tausch geschehen auf eigene Gefahr.

### Bekannte Einschränkungen

- Die `workbench.library` ist nicht im ROM und muss auf der Festplatte liegen.
- Ein Softkick mit BlizKick braucht eine Karte mit MapROM. Karten ohne (gemeldet zum Beispiel bei einer Apollo und einer SX32 Pro) brauchen einen anderen Softkicker.
- Gemeldete Probleme 2006: kein Ergebnis mit BlizKick an einem Amiga 2000 mit Blizzard 2060, kein Bild mit einer ACA630 (mit einer MTec 630 dagegen schon) und kein Start mit einer Apollo 1260 über 80 MHz. Der Amiga 600 wurde damals nicht getestet.
- Workbench 3.9 ist für den 68020 und besser gemacht. Für den 68000 mussten CLI-Befehle wie `MakeDir` und `IPrefs` durch ihre 3.1-Versionen ersetzt werden. Eine vollständige 68000-Workbench-3.9 blieb anderen überlassen.
- `workbench.library` 45.130 erzeugt falsche Textfarben.
- Manche Systeme mit alten Systempartitionen stürzen ab, wenn `SetPatch` das ROM-Update von BoingBag 2 noch einmal einspielen will.

### Versionsgeschichte

| Version | Datum | Beschreibung |
|---------|-------|--------------|
| `icon.library` 45.4 | 2006-03/04 | Voraussetzung für eine 68000-Version, läuft ab 68020 aus dem ROM |
| `icon.library` 45.5 | 2006-04-23 | Kernstück des Projekts, läuft auf dem 68000 aus dem ROM |
| Beta 6 (ROM-Satz) | 2006-05 | A500 bis A2000, A1200, A3000, A4000, A4000T |
| TwinKick 3.9 | 2006-05-15 | Erster Boot von Kickstart 3.9 auf einem Amiga 1000 mit 68000, `FileSystem` 45.15 |
| TwinKick 3.9 V45.59 Beta rc2 | 2006-05-21 | Neues Bootbild |
| 45.60 | *unbekannt* | Interne Entwicklungsversion, nie veröffentlicht |

---

## Gallery / Galerie

<!-- TODO: Bilder liegen in images/ und werden vom Autor in besserer Qualität nachgereicht. Gedacht sind:
- SysInfo-Screenshot vom ersten A1000 mit Kickstart 3.9 (2006-05-15)
- A1000 mit TwinKick-3.9-Bootbild (640x470, 8 Farben), Foto oder Screenshot (2006-05-21)
- Foto eines Testrechners (zum Beispiel A1200) mit Kickstart 3.9
- Standbild aus dem Video (TwinKick 3.9 V45.59 Beta) -->

---

## References / Quellen

- Video "Twinkick39 (Beta)", YouTube, spätere Wiederveröffentlichung des Videos von 2006 / later re-upload of the 2006 video: <https://www.youtube.com/watch?v=j591ItADSsc>
- DoobreyNet Homepage (Remus, RomSplit): <http://www.doobreynet.co.uk/>
- AmiKit, patches for the unofficial BoingBag 3 modules: <http://amikit.amiga.sk/patches.htm>
- a1k.org Forum, test discussions of Kickstart 3.9, April to May 2006
- a1k.org: [Neue User stellen sich vor & wichtige Infos für den Forumseinstieg](https://www.a1k.org/forum/index.php?threads/12865/) 
- a1k.org: [Die Geschichte von a1k.org](https://www.a1k.org/forum/showthread.php?t=26930) 
- a1k.org: [The Amiga Inc Story - Now and before (2000-2018)](https://www.a1k.org/forum/index.php?threads/1206/) 

---

## Notes / Hinweise

**EN:** Thanks to the whole community that tested, reported and discussed in 2006. Their test reports on real hardware and in emulation shaped the ROM versions. Remus and RomSplit are the work of Doobrey, not mine. The `romboot` 44.3 module was published much later and is not part of the Kickstart 3.9 project itself; see [romboot.library](../romboot/).

**DE:** Dank an die ganze Community, die 2006 getestet, berichtet und diskutiert hat. Ihre Testberichte von echter Hardware und aus der Emulation haben die ROM-Versionen geprägt. Remus und RomSplit sind das Werk von Doobrey, nicht meines. Das Modul `romboot` 44.3 wurde viel später veröffentlicht und gehört nicht zum eigentlichen Projekt Kickstart 3.9; siehe [romboot.library](../romboot/).

---

<sub>Project page last updated / Seite zuletzt aktualisiert: 2026-12-13</sub>
