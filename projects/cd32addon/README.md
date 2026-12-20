# CD32 Add-on / Amiga CD32 emulation add-on for Recalbox

> **EN:** The CD32 Add-on brings the Amiga CD32 as a new gaming system to Recalbox. It is based on the UAE4ARM emulator and needs neither a keyboard nor a mouse: games run from CD images and are played with the controller.
>
> **DE:** Das CD32 Add-on bringt die Amiga CD32 als neues Spielsystem in Recalbox. Es beruht auf dem Emulator UAE4ARM und braucht weder Tastatur noch Maus: Die Spiele laufen von CD-Images und werden mit dem Controller gespielt.

## Release Information / Eckdaten

| | |
|---|---|
| **Project start / Projektbeginn** | 2017-04 (thread opened on 2017-04-09 / Thread eröffnet am 2017-04-09) |
| **First release / Erste Veröffentlichung** | 2017-04-09 (how-to with video in the Recalbox forum; the archive was replaced on 2017-04-10 / Anleitung mit Video im Recalbox-Forum; das Archiv wurde am 2017-04-10 ersetzt) |
| **Latest version / Aktuelle Version** | no version number given; archive `cd32-addon` with the ReadMe of 2017-04-10 (labelled "CD32-Beta"), theme graphics up to 2018-06-13 (file dates) / keine Versionsnummer angegeben; Archiv `cd32-addon` mit der ReadMe vom 2017-04-10 (als „CD32-Beta“ bezeichnet), Theme-Grafiken bis 2018-06-13 (Dateidaten) |
| **Also known as / Auch bekannt als** | `cd32-addon` (name of the archive / Name des Archivs), "AMIGA CD32 EMULATION - HOW TO -" (thread title / Threadtitel) |
| **Platform / Plattform** | Recalbox and Batocera on the Raspberry Pi 1, 2 and 3 / Recalbox und Batocera auf dem Raspberry Pi 1, 2 und 3 |
| **Type / Art** | Software (scripts, configuration files, emulator binaries and libraries, theme) / Software (Skripte, Konfigurationsdateien, Emulator-Binaries und Bibliotheken, Theme) |
| **Status** | Archived: obsolete, because the developers of Recalbox and Batocera took up the idea and built it in / Archiviert: überholt, weil die Entwickler von Recalbox und Batocera die Idee aufgegriffen und eingebaut haben |
| **Distribution / Verbreitung** | Recalbox forum, download link in the thread (Zippyshare) / Recalbox-Forum, Download-Link im Thread (Zippyshare) |
| **License / Lizenz** | *zu ergänzen / to be added* |
| **Original / Vorlage** | UAE4ARM emulator (binaries for Raspberry Pi 1, 2 and 3; origin *zu ergänzen / to be added*), Recalbox and Batocera by their teams; the Kickstart ROMs and the games are not included / UAE4ARM-Emulator (Binaries für Raspberry Pi 1, 2 und 3; Herkunft *zu ergänzen / to be added*), Recalbox und Batocera von deren Teams; die Kickstart-ROMs und die Spiele liegen nicht bei |
| **Related projects / Verwandte Projekte** | [DTV64 Add-on](../dtv64addon/) · [PiGRRL](../pigrrl/) |

<!-- TODO: Status "überholt" auch für die CD32 bestätigen (ab welcher Version ist die CD32-Emulation in Recalbox und Batocera eingebaut?). -->
<!-- TODO: Batocera: Thread und ReadMe nennen nur Recalbox. Wann und wie kam Batocera dazu (Übersicht: Recalbox / Batocera)? -->
<!-- TODO: Lizenz der Skripte und Konfigurationsdateien ergänzen. UAE4ARM stammt von anderen (Herkunft und Version der drei Binaries ergänzen). -->
<!-- TODO: Haftungsausschluss gewünscht? Die Installation greift in Systemdateien von Recalbox ein. -->

---

## English

### Overview

The CD32 Add-on adds the Amiga CD32 as a new system to Recalbox. It consists of scripts and configuration files that start the emulator UAE4ARM with the right settings, the emulator binaries for the Raspberry Pi 1, 2 and 3 with the libraries they need, and an EmulationStation theme for the new menu entry. The Kickstart ROMs and the games are not included.

The CD32 is a variant of the Amiga computers that works without keyboard and mouse. The add-on appeared in the Recalbox forum on 2017-04-09 as "AMIGA CD32 EMULATION - HOW TO -", with a video. It is obsolete today: the developers of Recalbox and Batocera took up the idea and built it in.

### Why it was made

When I set up Recalbox and Batocera for my son, I noticed that there was no emulation of the DTV64 and the CD32. <!-- TODO: Bestätigen, dass der Hinweis auf den Sohn (ohne Namen) so auf die Seite darf. --> Both are variants of full computers, but they work without a keyboard.

Instead of writing complicated scripts for every single game, I moved the problem to the level of the emulated system. The community there had long since created adapted ROMs (DTV64, see [DTV64 Add-on](../dtv64addon/)) and CDs with good WHDLoad scripts (CD32). That way, the problem of the missing keyboard simply disappeared.

My add-ons were basically only meant to open the developers' eyes, because they had somehow fixated on computer emulation.

### Background

On the CD32, as I wrote in the introduction in the forum, nearly all well-known Amiga games can be reached. I mentioned over 150 special CD32 versions with improved graphics and extras, and compilation CDs with more than 20 years of WHDLoad experience, which hold many games for the A500 and A1200. Because of the missing mouse and keyboard, these games and compilation CDs are made for a gaming distribution. <!-- TODO: Bestätigen, dass diese Zusammenfassung des ersten Beitrags so auf die Seite darf (Zahl "über 150" ist deine Angabe). -->

### Project History

On 2017-04-09, I opened the thread "AMIGA CD32 EMULATION - HOW TO -" in the Recalbox forum, with a how-to video on YouTube. A second post of mine on the same day was deleted. The next day, a forum member pointed to the forum rules, which do not allow links to copyrighted content. I changed the archive on 2017-04-10: the BIOS files and the game image are now empty placeholder files, and the emulator binaries for the Raspberry Pi 1 and 2 were added to the existing one for the Pi 3. <!-- TODO: Bestätigen, dass diese Formulierung zur Änderung des Archivs so stehen darf. -->

On 2017-04-16, RustyMG confirmed that the instructions work and that the CD32 functionality is added within minutes. Games return to the menu correctly. Games made of several files with audio tracks, however, played no sound. I answered that I had the same problem, that the solution was to switch the detection from `iso` to `cue`, and that I would update the how-to and the archive.

On 2017-04-17, I reported test results: more than 50 games ran without problems, and some had graphic glitches or did not respond. One intro crashed UAE4ARM and Recalbox. voljega remarked that the games run on the Amiga 600 and 1200, and that NTSC mode helped for one of them. The same day, I posted the short CUE fix: in `es_systems.cfg` the extension list changes to `.cue`, and in the start script the check for `iso` changes to `cue`. Combining ISO and CUE detection would list games twice, as the older PSX emulation of Recalbox 4.1 did, so I recommended CUE only, with a CUE file for every ISO. On 2017-04-18, I explained the four lists in `amigacd32/CDS/` for the video mode of single games, and that this should later be replaced by a better integration into the CUE file. I called the switch to CUE hopefully the last big change.

On 2017-04-23, I posted a list of 87 entries of special CD32 versions that I had tested successfully. RustyMG answered that some of them load but do not run correctly. <!-- TODO: Die Seiten 2 bis 8 des Threads sind nicht gespeichert (Thread hat 8 Seiten, gespeichert ist Seite 1 bis 2017-04-24). Gab es eine neuere Fassung des Archivs mit CUE, eine Endversion, und wann kam die Integration in Recalbox? Oder sind die Seiten nicht mehr auffindbar? -->

On 2019-01-09, I wrote in the [PiGRRL](../pigrrl/) thread that I had added two add-ons to it: the C64DTV one and an Amiga CD32 one based on UAE4ARM (see [DTV64 Add-on](../dtv64addon/)).

The developers of Recalbox and Batocera took up the idea quite quickly and built it in, so my add-on has long been obsolete.

### Technical Description

The archive `cd32-addon` has the same directory layout as the target system, so its directories are copied to the Pi one by one:

- `CD32_ReadMe.txt`: short install instructions (see below)
- `etc/emulationstation/ADD_TO___es_systems.cfg`: the system entry for `es_systems.cfg`
- `etc/emulationstation/themes/recalbox/amigacd32/`: the EmulationStation theme with `theme.xml`, `custom.xml` and graphics in SVG format
- `recalbox/share/bios/`: two empty placeholder files for the Kickstart ROMs
- `recalbox/share/roms/amigacd32/`: the ROM directory with an empty placeholder game image, a service entry `CDS` and four lists for the video mode
- `usr/bin/uae4arm/`: the emulator binaries for the Raspberry Pi 1, 2 and 3, the start script, four configuration files and the data files of UAE4ARM
- `lib/`: the libraries that UAE4ARM needs

**System entry.** The new system is called AmigaCD32 (internal name `amigacd32`). Its ROM path is `/recalbox/share/roms/amigacd32`, it uses the theme `amigacd32` and the emulator `uae4arm`, and it starts games with the script `/usr/bin/uae4arm/scripts/start.sh %ROM%`. In the archive, the system accepts `.iso` files. The CUE variant from the thread (`.cue` instead of `.iso`) is not in the archive.

**Start script.** The script starts UAE4ARM with one of four configurations, depending on the lists in `CDS/`: PAL fullscreen, PAL overscan, NTSC fullscreen or NTSC overscan. A game is entered by its name in one of the lists. Games that are in no list run in PAL overscan. The lists are meant for games that need another screen mode; in the thread, I wrote that they should later be replaced by an integration of the video mode into the CUE file.

**Emulation settings.** The configurations emulate a CD32 with the AGA chipset, a 68020 processor, the CD drive, the chunky-to-planar converter and the NVRAM. The first joystick port is a CD32 pad. The emulator GUI is switched off, and the output size is 704 x 256 pixels in the PAL variant. <!-- TODO: Bestätigen, dass diese Zusammenfassung der .uae-Dateien so stimmt (Auflösungen der anderen Varianten, Bedeutung von "overscan"). -->

**BIOS files.** UAE4ARM needs the Kickstart ROM 3.1 rev 40.60 of the CD32 and the CD32 extended ROM rev 40.60. They are not included. According to the ReadMe, they are copied to `/recalbox/share/bios/` and renamed `cd32_base.rom` and `cd32_ext.rom`.

**Service entry.** The ROM directory has a special entry `CDS`, which appears in the game list as "Amiga CD32 Settings" with the description "Advanced Configurator for CD32 game settings". It has its own configuration (`CDS/CDS.uae`). <!-- TODO: Was genau ist "CDS" und was macht es (ein CD-Image von dir?). -->

**Theme.** The theme `amigacd32` shows a logo, a picture of the console, the CD32 pad, a disc and an info page with data about the system. The graphics and the info texts are not part of this repository. <!-- TODO: Bestätigen, dass die SVG-Grafiken (Logo, Konsole, Pad, CD) und die Texte in custom.xml von dir stammen (wie beim DTV64 Add-on). Die Grafiken zeigen den Commodore- und den Amiga-CD32-Schriftzug und kommen daher nicht ins Repo. -->

<details>
<summary>Installation steps / Installationsschritte (from the ReadMe in the archive, shortened / aus der ReadMe im Archiv, gekürzt)</summary>

1. In `usr/bin/uae4arm/`, rename the emulator binary for your Pi (`uae4arm-rpi1`, `uae4arm-rpi2` or `uae4arm-rpi3`) to `uae4arm`, and delete the other two.
2. Copy the two BIOS files (Kickstart v3.1 rev 40.60 of the CD32 and the CD32 extended ROM rev 40.60) to `recalbox/share/bios/` and rename them `cd32_base.rom` and `cd32_ext.rom`.
3. Replace the placeholder game image (0 bytes) in `recalbox/share/roms/amigacd32/` by your own game image.
4. Follow the how-to video: <https://youtu.be/a6Oi-TOOVCw>

The file `ADD_TO___es_systems.cfg` has to be added to `/etc/emulationstation/es_systems.cfg`, as its name says.

</details>

### Features

- The Amiga CD32 as a new gaming system in the EmulationStation menu of Recalbox
- Emulation with UAE4ARM, with binaries for the Raspberry Pi 1, 2 and 3
- The first joystick port works as a CD32 pad, so no keyboard and no mouse are needed
- Four screen modes (PAL and NTSC, fullscreen and overscan), selected per game with lists; PAL overscan is the default
- A service entry "Amiga CD32 Settings" (`CDS`)
- An EmulationStation theme for the new system
- CD images as `.iso` in the archive; `.cue` with the fix from the thread, which also supports games made of several files with audio tracks

### Requirements

- A Raspberry Pi 1, 2 or 3 with Recalbox (the Recalbox of April 2017)
- A controller; no keyboard and no mouse
- The Kickstart ROM 3.1 rev 40.60 of the CD32 and the CD32 extended ROM rev 40.60, named `cd32_base.rom` and `cd32_ext.rom` (not included)
- CD32 game images, your own copies (not included)

### Installation and Usage

With current versions of Recalbox and Batocera, this installation is no longer needed, because the CD32 emulation is built in. The steps are kept as a record. They are in the details block above. After the installation, the new system appears in EmulationStation, and the game images are placed in the ROM directory of the new system.

### Known Limitations

- The add-on is obsolete. The CD32 emulation has been part of Recalbox and Batocera for many versions. <!-- TODO: Bestätigen (siehe Eckdaten). -->
- Games made of several files with audio tracks did not play any sound with the `iso` variant of the archive. The fix with `cue` is described in the thread, but it is not in the archive.
- In my tests of April 2017, more than 50 games ran without problems. Some had graphic glitches or did not respond, and one intro crashed UAE4ARM and Recalbox. RustyMG also found games that load but do not run correctly.
- NTSC games sometimes need another screen mode, which has to be set with the lists.
- The install instructions are for the Recalbox of that time. It is not maintained for current versions. Tested systems: RustyMG (Recalbox, April 2017) and me (*zu ergänzen / to be added*).
- The download link in the thread (Zippyshare) may not work any more.

### Version History

| Date | Notes |
|------|-------|
| 2017-04-09 | How-to thread with a video; first archive |
| 2017-04-10 | Archive replaced: BIOS and game image as empty placeholder files, emulator binaries for the Raspberry Pi 1 and 2 added to the one for the Pi 3 |
| 2017-04-17 | CUE fix described in the thread (`.cue` in `es_systems.cfg` and in the start script), not in the archive |
| 2018-06-13 (file date) | State of the archive as provided: ReadMe of 2017-04-10, scripts of 2017-04-07 and 2017-04-08, theme graphics of 2018 |

---

## Deutsch

### Übersicht

Das CD32 Add-on bringt die Amiga CD32 als neues System in Recalbox. Es besteht aus Skripten und Konfigurationsdateien, die den Emulator UAE4ARM mit den passenden Einstellungen starten, den Emulator-Binaries für den Raspberry Pi 1, 2 und 3 mit den benötigten Bibliotheken und einem EmulationStation-Theme für den neuen Menüeintrag. Die Kickstart-ROMs und die Spiele liegen nicht bei.

Die CD32 ist eine Abwandlung der Amiga-Computer, die ohne Tastatur und Maus auskommt. Das Add-on erschien am 9. April 2017 im Recalbox-Forum als „AMIGA CD32 EMULATION - HOW TO -“, mit einem Video. Heute ist es überholt: Die Entwickler von Recalbox und Batocera haben die Idee aufgegriffen und eingebaut.

### Warum es entstand

Als ich für meinen Sohn Recalbox und Batocera aufgesetzt habe, fiel mir auf, dass es keine Emulation des DTV64 und der CD32 gab. <!-- TODO: Bestätigen, dass der Hinweis auf den Sohn (ohne Namen) so auf die Seite darf. --> Beides sind Abwandlungen von vollwertigen Computern, kommen aber ohne Tastatur aus.

Statt komplizierter Skripte für jedes einzelne Spiel habe ich das Problem auf die Ebene des emulierten Systems heruntergebrochen. Dort hatte die Community schon längst angepasste ROMs (DTV64, siehe [DTV64 Add-on](../dtv64addon/)) und CDs mit guten WHDLoad-Skripten (CD32) erstellt. So hat sich das Problem der fehlenden Tastatur in nichts aufgelöst.

Meine Add-ons waren im Grunde nur dazu da, den Entwicklern die Augen zu öffnen, weil sie sich irgendwie in die Computer-Emulation verbissen hatten.

### Hintergrund

Auf der CD32 sind, wie ich in der Einleitung im Forum schrieb, nahezu alle bekannten Amiga-Spiele erreichbar. Ich nannte über 150 spezielle CD32-Versionen mit verbesserter Grafik und Extras sowie Compilation-CDs mit mehr als 20 Jahren WHDLoad-Erfahrung, die viele Spiele für A500 und A1200 enthalten. Wegen der fehlenden Maus und Tastatur sind diese Spiele und Compilation-CDs für eine Spieledistribution gemacht. <!-- TODO: Bestätigen, dass diese Zusammenfassung des ersten Beitrags so auf die Seite darf (Zahl "über 150" ist deine Angabe). -->

### Projektgeschichte

Am 9. April 2017 habe ich im Recalbox-Forum den Thread „AMIGA CD32 EMULATION - HOW TO -“ eröffnet, mit einem Anleitungsvideo auf YouTube. Ein zweiter Beitrag von mir am selben Tag wurde gelöscht. Am nächsten Tag wies ein Forenmitglied auf die Forenregeln hin, die Links zu urheberrechtlich geschützten Inhalten nicht erlauben. Ich habe das Archiv am 10. April 2017 geändert: Die BIOS-Dateien und das Spiel-Image sind jetzt leere Platzhalterdateien, und zum vorhandenen Emulator-Binary für den Pi 3 kamen die Binaries für den Raspberry Pi 1 und 2 hinzu. <!-- TODO: Bestätigen, dass diese Formulierung zur Änderung des Archivs so stehen darf. -->

Am 16. April 2017 bestätigte RustyMG, dass die Anleitung funktioniert und die CD32-Funktion innerhalb von Minuten hinzukommt. Die Spiele kehren korrekt ins Menü zurück. Spiele aus mehreren Dateien mit Audiospuren spielten allerdings keinen Ton. Ich antwortete, dass ich dasselbe Problem hatte, dass die Lösung darin liegt, die Erkennung von `iso` auf `cue` umzustellen, und dass ich die Anleitung und das Archiv aktualisieren würde.

Am 17. April 2017 meldete ich Testergebnisse: Mehr als 50 Spiele liefen ohne Probleme, einige hatten Grafikfehler oder reagierten nicht. Ein Intro brachte UAE4ARM und Recalbox zum Absturz. voljega merkte an, dass die Spiele auf dem Amiga 600 und 1200 laufen und dass der NTSC-Modus bei einem davon half. Am selben Tag stellte ich den kurzen CUE-Fix ein: In `es_systems.cfg` ändert sich die Endungsliste auf `.cue`, und im Startskript wird die Abfrage `iso` auf `cue` geändert. Würde man ISO- und CUE-Erkennung kombinieren, würden Spiele doppelt aufgelistet, wie bei der älteren PSX-Emulation von Recalbox 4.1, deshalb empfahl ich nur CUE, mit einer CUE-Datei für jedes ISO. Am 18. April 2017 erklärte ich die vier Listen in `amigacd32/CDS/` für den Videomodus einzelner Spiele und dass das später durch eine bessere Integration in die CUE-Datei ersetzt werden soll. Die Umstellung auf CUE nannte ich hoffentlich die letzte große Änderung.

Am 23. April 2017 stellte ich eine Liste mit 87 Einträgen spezieller CD32-Versionen ein, die ich erfolgreich getestet hatte. RustyMG antwortete, dass einige davon zwar laden, aber nicht richtig laufen. <!-- TODO: Die Seiten 2 bis 8 des Threads sind nicht gespeichert (Thread hat 8 Seiten, gespeichert ist Seite 1 bis 2017-04-24). Gab es eine neuere Fassung des Archivs mit CUE, eine Endversion, und wann kam die Integration in Recalbox? Oder sind die Seiten nicht mehr auffindbar? -->

Am 9. Januar 2019 schrieb ich im Thread zu [PiGRRL](../pigrrl/), dass ich dort zwei Add-ons ergänzt hatte: das C64DTV-Add-on und eines für die Amiga CD32 auf Basis von UAE4ARM (siehe [DTV64 Add-on](../dtv64addon/)).

Die Entwickler von Recalbox und Batocera haben die Idee recht schnell aufgegriffen und eingebaut, mein Add-on ist also schon lange überholt.

### Technische Beschreibung

Das Archiv `cd32-addon` hat dieselbe Verzeichnisstruktur wie das Zielsystem, seine Verzeichnisse werden also einzeln auf den Pi kopiert:

- `CD32_ReadMe.txt`: kurze Installationsanleitung (siehe unten)
- `etc/emulationstation/ADD_TO___es_systems.cfg`: der Systemeintrag für `es_systems.cfg`
- `etc/emulationstation/themes/recalbox/amigacd32/`: das EmulationStation-Theme mit `theme.xml`, `custom.xml` und Grafiken im SVG-Format
- `recalbox/share/bios/`: zwei leere Platzhalterdateien für die Kickstart-ROMs
- `recalbox/share/roms/amigacd32/`: das ROM-Verzeichnis mit einem leeren Platzhalter-Spiel-Image, einem Serviceeintrag `CDS` und vier Listen für den Videomodus
- `usr/bin/uae4arm/`: die Emulator-Binaries für den Raspberry Pi 1, 2 und 3, das Startskript, vier Konfigurationsdateien und die Datendateien von UAE4ARM
- `lib/`: die Bibliotheken, die UAE4ARM braucht

**Systemeintrag.** Das neue System heißt AmigaCD32 (interner Name `amigacd32`). Sein ROM-Pfad ist `/recalbox/share/roms/amigacd32`, es verwendet das Theme `amigacd32` und den Emulator `uae4arm`, und es startet Spiele mit dem Skript `/usr/bin/uae4arm/scripts/start.sh %ROM%`. Im Archiv akzeptiert das System `.iso`-Dateien. Die CUE-Variante aus dem Thread (`.cue` statt `.iso`) liegt nicht im Archiv.

**Startskript.** Das Skript startet UAE4ARM mit einer von vier Konfigurationen, abhängig von den Listen in `CDS/`: PAL Vollbild, PAL Overscan, NTSC Vollbild oder NTSC Overscan. Ein Spiel wird mit seinem Namen in eine der Listen eingetragen. Spiele, die in keiner Liste stehen, laufen in PAL Overscan. Die Listen sind für Spiele gedacht, die einen anderen Bildschirmmodus brauchen; im Thread schrieb ich, dass sie später durch eine Integration des Videomodus in die CUE-Datei ersetzt werden sollen.

**Emulationseinstellungen.** Die Konfigurationen emulieren eine CD32 mit dem AGA-Chipsatz, einem 68020-Prozessor, dem CD-Laufwerk, dem Chunky-to-Planar-Wandler und dem NVRAM. Der erste Joystickport ist ein CD32-Pad. Die Emulator-GUI ist abgeschaltet, und die Ausgabegröße beträgt in der PAL-Variante 704 x 256 Pixel. <!-- TODO: Bestätigen, dass diese Zusammenfassung der .uae-Dateien so stimmt (Auflösungen der anderen Varianten, Bedeutung von "overscan"). -->

**BIOS-Dateien.** UAE4ARM braucht das Kickstart-ROM 3.1 rev 40.60 der CD32 und das CD32-Extended-ROM rev 40.60. Sie liegen nicht bei. Laut ReadMe werden sie nach `/recalbox/share/bios/` kopiert und in `cd32_base.rom` und `cd32_ext.rom` umbenannt.

**Serviceeintrag.** Das ROM-Verzeichnis hat einen besonderen Eintrag `CDS`, der in der Spieleliste als „Amiga CD32 Settings“ mit der Beschreibung „Advanced Configurator for CD32 game settings“ erscheint. Er hat eine eigene Konfiguration (`CDS/CDS.uae`). <!-- TODO: Was genau ist "CDS" und was macht es (ein CD-Image von dir?). -->

**Theme.** Das Theme `amigacd32` zeigt ein Logo, ein Bild der Konsole, das CD32-Pad, eine CD und eine Infoseite mit Angaben zum System. Die Grafiken und die Info-Texte gehören nicht in dieses Repo. <!-- TODO: Bestätigen, dass die SVG-Grafiken (Logo, Konsole, Pad, CD) und die Texte in custom.xml von dir stammen (wie beim DTV64 Add-on). Die Grafiken zeigen den Commodore- und den Amiga-CD32-Schriftzug und kommen daher nicht ins Repo. -->

<details>
<summary>Installationsschritte / Installation steps (aus der ReadMe im Archiv, gekürzt / from the ReadMe in the archive, shortened)</summary>

1. In `usr/bin/uae4arm/` das Emulator-Binary für den eigenen Pi (`uae4arm-rpi1`, `uae4arm-rpi2` oder `uae4arm-rpi3`) in `uae4arm` umbenennen und die beiden anderen löschen.
2. Die zwei BIOS-Dateien (Kickstart v3.1 rev 40.60 der CD32 und CD32-Extended-ROM rev 40.60) nach `recalbox/share/bios/` kopieren und in `cd32_base.rom` und `cd32_ext.rom` umbenennen.
3. Das Platzhalter-Spiel-Image (0 Bytes) in `recalbox/share/roms/amigacd32/` durch ein eigenes Spiel-Image ersetzen.
4. Dem Anleitungsvideo folgen: <https://youtu.be/a6Oi-TOOVCw>

Die Datei `ADD_TO___es_systems.cfg` muss, wie ihr Name sagt, in `/etc/emulationstation/es_systems.cfg` ergänzt werden.

</details>

### Funktionen

- Die Amiga CD32 als neues Spielsystem im EmulationStation-Menü von Recalbox
- Emulation mit UAE4ARM, mit Binaries für den Raspberry Pi 1, 2 und 3
- Der erste Joystickport arbeitet als CD32-Pad, daher sind keine Tastatur und keine Maus nötig
- Vier Bildschirmmodi (PAL und NTSC, Vollbild und Overscan), pro Spiel über Listen gewählt; PAL Overscan ist die Voreinstellung
- Ein Serviceeintrag „Amiga CD32 Settings“ (`CDS`)
- Ein EmulationStation-Theme für das neue System
- CD-Images als `.iso` im Archiv; `.cue` mit dem Fix aus dem Thread, der auch Spiele aus mehreren Dateien mit Audiospuren unterstützt

### Voraussetzungen

- Ein Raspberry Pi 1, 2 oder 3 mit Recalbox (dem Recalbox vom April 2017)
- Ein Controller; keine Tastatur und keine Maus
- Das Kickstart-ROM 3.1 rev 40.60 der CD32 und das CD32-Extended-ROM rev 40.60, benannt `cd32_base.rom` und `cd32_ext.rom` (liegen nicht bei)
- CD32-Spiel-Images, eigene Kopien (liegen nicht bei)

### Installation und Verwendung

Mit aktuellen Versionen von Recalbox und Batocera ist diese Installation nicht mehr nötig, weil die CD32-Emulation eingebaut ist. Die Schritte bleiben als Dokumentation erhalten. Sie stehen oben im Detail-Block. Nach der Installation erscheint das neue System in EmulationStation, und die Spiel-Images kommen ins ROM-Verzeichnis des neuen Systems.

### Bekannte Einschränkungen

- Das Add-on ist überholt. Die CD32-Emulation ist seit vielen Versionen Bestandteil von Recalbox und Batocera. <!-- TODO: Bestätigen (siehe Eckdaten). -->
- Spiele aus mehreren Dateien mit Audiospuren spielten mit der `iso`-Variante des Archivs keinen Ton. Der Fix mit `cue` ist im Thread beschrieben, liegt aber nicht im Archiv.
- Bei meinen Tests im April 2017 liefen mehr als 50 Spiele ohne Probleme. Einige hatten Grafikfehler oder reagierten nicht, und ein Intro brachte UAE4ARM und Recalbox zum Absturz. RustyMG fand außerdem Spiele, die zwar laden, aber nicht richtig laufen.
- NTSC-Spiele brauchen manchmal einen anderen Bildschirmmodus, der über die Listen eingestellt werden muss.
- Die Installationsanleitung gilt für das damalige Recalbox. Es wird für aktuelle Versionen nicht gepflegt. Getestete Systeme: RustyMG (Recalbox, April 2017) und ich (*zu ergänzen / to be added*).
- Der Download-Link im Thread (Zippyshare) funktioniert möglicherweise nicht mehr.

### Versionsgeschichte

| Datum | Beschreibung |
|-------|--------------|
| 2017-04-09 | Anleitungs-Thread mit Video; erstes Archiv |
| 2017-04-10 | Archiv ersetzt: BIOS und Spiel-Image als leere Platzhalterdateien, Emulator-Binaries für den Raspberry Pi 1 und 2 zu dem für den Pi 3 ergänzt |
| 2017-04-17 | CUE-Fix im Thread beschrieben (`.cue` in `es_systems.cfg` und im Startskript), nicht im Archiv |
| 2018-06-13 (Dateidatum) | Stand des Archivs wie bereitgestellt: ReadMe vom 2017-04-10, Skripte vom 2017-04-07 und 2017-04-08, Theme-Grafiken von 2018 |

---

## Gallery / Galerie

### Screenshots

<!-- TODO: Screenshots des CD32-Menüeintrags in EmulationStation und eines laufenden Spiels (kommen von dir). Das Anleitungsvideo auf YouTube ist unter Quellen verlinkt. Das Cover und die Bilder im ROM-Ordner (fremde Bilder) kommen nicht ins Repo. Ablage in images/, Bildunterschrift mit Was und Jahr. -->

### Photos / Fotos

<!-- TODO (optional): Foto des Add-ons im Einsatz (Raspberry Pi mit Fernseher oder PiGRRL). -->

---

## Downloads

| File / Datei | Version | Date / Datum | Source / Quelle |
|---|---|---|---|
| `cd32-addon` (archive / Archiv) | – | 2018-06-13 (file date / Dateidatum) | Provided by the author; earlier version in the Recalbox forum via Zippyshare / Vom Autor bereitgestellt; frühere Fassung im Recalbox-Forum über Zippyshare |

<!-- TODO: Ist das bereitgestellte Archiv die Endfassung? Die ReadMe nennt "CD32-Beta" und das Archiv ist die ISO-Variante (ohne CUE-Fix). Fragwürdige Teile kommen nicht ins Repo: Grafiken mit Commodore- und Amiga-Schriftzug (`console.svg`, `logo.svg`, `game.svg`, Pads), das Cover und das Bild `CDS.jpg` im ROM-Ordner, fremde Binaries und Bibliotheken (UAE4ARM; Lizenz und Herkunft klären). Die Zippyshare-Links aus dem Thread sind nicht geprüft. -->

---

## References / Quellen

- Recalbox forum, thread "AMIGA CD32 EMULATION - HOW TO -", started by me on 2017-04-09 (only page 1 of 8 is known): <https://forum.recalbox.com/topic/7331/amiga-cd32-emulation-how-to>; archived copy in the Internet Archive: <https://web.archive.org/web/20191210190928/https://forum.recalbox.com/topic/7331/amiga-cd32-emulation-how-to> / Recalbox-Forum, Thread „AMIGA CD32 EMULATION - HOW TO -“, von mir begonnen am 2017-04-09 (nur Seite 1 von 8 ist bekannt); archivierte Kopie im Internet Archive
- How-to video on YouTube, named in the thread and in the ReadMe: <https://youtu.be/a6Oi-TOOVCw> / Anleitungsvideo auf YouTube, im Thread und in der ReadMe genannt
- Recalbox forum, thread "PiGRRL (ZeroW)", started by me on 2018-06-23, with my post of 2019-01-09 about the two add-ons: <https://forum.recalbox.com/topic/14483/pigrrl-zerow> / Recalbox-Forum, Thread „PiGRRL (ZeroW)“, von mir begonnen am 2018-06-23, mit meinem Beitrag vom 2019-01-09 zu den beiden Add-ons

<!-- TODO: Links nicht geprüft (forum.recalbox.com, web.archive.org und YouTube wurden von hier aus nicht abgerufen, die Texte wurden vom Autor als gespeicherte Seiten bereitgestellt). -->

---

## Notes / Hinweise

**EN:** Thanks to RustyMG for the extensive testing and the useful hints about multi-file games, and to voljega for the hint about the NTSC mode.

**DE:** Dank an RustyMG für das ausführliche Testen und die nützlichen Hinweise zu Spielen aus mehreren Dateien und an voljega für den Hinweis zum NTSC-Modus.

<!-- TODO: Dankesliste bestätigen. -->

---

<sub>Project page last updated / Seite zuletzt aktualisiert: 2026-12-19</sub>
