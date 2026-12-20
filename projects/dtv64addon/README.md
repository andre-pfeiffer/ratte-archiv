# DTV64 Add-on / C64 DTV emulation add-on for Recalbox and Batocera

> **EN:** The DTV64 Add-on adds the C64 Direct-to-TV (C64DTV) as a new gaming system to Recalbox and Batocera. It is based on the VICE emulator `x64dtv` and needs no keyboard: all functions are mapped to the controller.
>
> **DE:** Das DTV64 Add-on bringt den C64 Direct-to-TV (C64DTV) als neues Spielsystem in Recalbox und Batocera. Es beruht auf dem VICE-Emulator `x64dtv` und braucht keine Tastatur: Alle Funktionen liegen auf dem Controller.

## Release Information / Eckdaten

| | |
|---|---|
| **Project start / Projektbeginn** | 2018-05 (thread opened on 2018-05-05 / Thread eröffnet am 2018-05-05) |
| **First release / Erste Veröffentlichung** | 2018-05-05 (add-on archive in the Recalbox forum / Add-on-Archiv im Recalbox-Forum) |
| **Latest version / Aktuelle Version** | no version number given; archive `dtv64-addon` with the ReadMe of 2018-05-12 and a theme graphic of 2018-06-10 (file dates) / keine Versionsnummer angegeben; Archiv `dtv64-addon` mit der ReadMe vom 2018-05-12 und einer Theme-Grafik vom 2018-06-10 (Dateidaten) |
| **Also known as / Auch bekannt als** | `dtv64-addon` (name of the archive / Name des Archivs), "C64DTV (Direct 2 TV) Emulation -AddOn-" (thread title / Threadtitel) |
| **Platform / Plattform** | Recalbox and Batocera on the Raspberry Pi / Recalbox und Batocera auf dem Raspberry Pi |
| **Type / Art** | Software (scripts, configuration files, emulator binary and libraries) / Software (Skripte, Konfigurationsdateien, Emulator-Binary und Bibliotheken) |
| **Status** | Archived: obsolete, because the DTV emulation has been part of Recalbox and Batocera for many versions / Archiviert: überholt, weil die DTV-Emulation seit vielen Versionen Bestandteil von Recalbox und Batocera ist |
| **Distribution / Verbreitung** | Recalbox forum, download links in the thread (Zippyshare) / Recalbox-Forum, Download-Links im Thread (Zippyshare) |
| **Original / Vorlage** | VICE emulator (`x64dtv` binary taken from Batocera, plus libraries and VICE data files), Recalbox and Batocera by their teams; the sample demo "Misery III" is by Tristar & Red Sector Inc.; the SVG graphics and the info texts of the theme are my own work / VICE-Emulator (`x64dtv`-Binary aus Batocera, dazu Bibliotheken und VICE-Datendateien), Recalbox und Batocera von deren Teams; die Beispiel-Demo „Misery III“ stammt von Tristar & Red Sector Inc.; die SVG-Grafiken und die Info-Texte des Themes sind meine eigene Arbeit |
| **Related projects / Verwandte Projekte** | [DTV64 Modding](../dtv64mod/) · [PiGRRL](../pigrrl/) · [CD32 Add-on](../cd32addon/) |

<!-- TODO: Lizenz der Skripte und Konfigurationsdateien ergänzen. Das VICE-Binary stammt aus Batocera (VICE steht meines Wissens unter der GPL, das bitte prüfen, bevor es ins Archiv kommt). Version des VICE-Binarys ergänzen. -->
<!-- TODO: Haftungsausschluss gewünscht? Die Installation greift in Systemdateien von Recalbox und Batocera ein (Wurzeldateisystem wird beschreibbar gemountet). -->

---

## English

### Overview

The DTV64 Add-on adds the C64 Direct-to-TV as a new system to the Raspberry Pi gaming distributions Recalbox and Batocera. It consists of scripts and configuration files, an EmulationStation theme with SVG graphics for the new menu entry, the emulator binary `x64dtv` from VICE with the libraries it needs, and a sample demo. Unlike the C64 computer system in Recalbox, it needs no keyboard, because all functions are mapped to the controller.

The add-on appeared in the Recalbox forum on 2018-05-05 under the title "C64DTV (Direct 2 TV) Emulation -AddOn-" and was updated several times in the following days. It is obsolete today: the developers of Recalbox and Batocera took up the idea and built the emulation in, and it has been part of both distributions for many versions.

### Why it was made

When I set up Recalbox and Batocera for my son, I noticed that there was no emulation of the DTV64 and the CD32. <!-- TODO: Bestätigen, dass der Hinweis auf den Sohn (ohne Namen) so auf die Seite darf. --> Both are variants of full computers, but they work without a keyboard. Operating the DTV64 with just a joystick inspired me to use it as the emulation basis, because a gaming distribution also has to work without a keyboard.

Instead of writing complicated scripts for every single game, I moved the problem to the level of the emulated system. The community there had long since created adapted ROMs (DTV64) and CDs with good WHDLoad scripts (CD32, see [CD32 Add-on](../cd32addon/)). That way, the problem of the missing keyboard simply disappeared.

My add-ons were basically only meant to open the developers' eyes, because they had somehow fixated on computer emulation. I introduced this one in the forum with the words "5 minutes for a new gaming system". <!-- TODO: Bestätigen, dass dieser Satz so (sinngemäß) auf die Seite darf. -->

### Background

The C64 DTV is a joystick with a built-in C64 and games. I worked on a real one in [DTV64 Modding](../dtv64mod/). Recalbox already had a C64 as a computer system, and that needs a keyboard. The DTV does not. Its flash ROM usually holds several games, and the community had already created adapted ROMs for it. The add-on can run such a ROM image (ROM mode) or a single program (single-game mode).

Recalbox and Batocera are related distributions, but they are not the same. I first assumed that the required binaries were included in Recalbox, because I had worked with Batocera before, where they are. That turned out to be wrong, and the differences between Recalbox and Batocera were larger than I had expected.

### Project History

On 2018-05-05, I opened the thread in the Recalbox forum and posted an archive with scripts and configuration files for the DTV64 system, together with a sample scene demo, "Misery III" by Tristar & Red Sector Inc. I wrote that no binaries were needed because everything was already included in Recalbox. <!-- TODO: Der erste Beitrag (am 2018-05-12 von Substring wegen des Archiv-Links bearbeitet) sagt weiter "keine Binaries nötig", die spätere Installationsanleitung kopiert aber `x64dtv` und Bibliotheken. Nicht angeglichen, bitte prüfen. -->

The same day, Secamfr tried it on a Raspberry Pi 3 with the latest Recalbox and got a black screen before it went back to EmulationStation. The binary `x64dtv` was missing in Recalbox. I posted the binary for download, but it still did not run. On 2018-05-06, I wrote that I use Batocera on a Raspberry Pi 3 B+, because it supports my newer hardware, and that Recalbox had no support for it. I found a Recalbox thread about C64 problems and planned to dig into it that evening.

On 2018-05-10, I had found the problem and the add-on ran on my test image. I offered Secamfr a private test archive, to avoid repeating the mistake. On 2018-05-12, I posted an updated user archive with new install instructions (WinSCP and PuTTY, for a fresh Recalbox 18.04.20, with extra steps for Batocera), which includes the binary and the libraries. On 2018-05-13, I thanked Substring for updating the archive link in the first post and asked for comments. Secamfr answered that now there is more Commodore on Recalbox.

On 2018-05-18, Secamfr published add-ons for the VIC-20 and, on 2018-05-19, for the Commodore Plus/4 and C16, both built on my add-on. Gaetan asked on 2018-05-20 whether these add-ons could be integrated into Recalbox. I answered on 2018-05-21 that I do not mind and that it depends on the Recalbox staff. Gaetan suggested asking Substring. The second page of the thread can no longer be found.

On 2018-06-23, I started the thread for [PiGRRL](../pigrrl/), my handheld project. On 2019-01-09, I wrote there that I had added the SPI driver for the display and two add-ons: the C64DTV one based on VICE and an Amiga CD32 one based on UAE4ARM (see [CD32 Add-on](../cd32addon/)).

The developers of Recalbox and Batocera took up the idea quite quickly and built it in. For many versions now, the DTV emulation has been part of both distributions, so my add-on has long been obsolete.

### Technical Description

The archive `dtv64-addon` has the same directory layout as the target system, so its directories are copied to the Pi one by one:

- `DTV64_ReadMe.txt`: the install instructions (see below)
- `etc/emulationstation/add2_es_systems.cfg.txt`: the system entry for `es_systems.cfg`
- `etc/emulationstation/themes/recalbox/c64dtv/`: the EmulationStation theme with `theme.xml`, `custom.xml` and two SVG graphics (`data/logo.svg` and `data/console.svg`)
- `recalbox/share/roms/c64dtv/`: the ROM directory with the sample demo
- `usr/bin/`: the emulator binary `x64dtv` and the directory `scripts/` with the start script `dtv64.sh` and six configuration files
- `usr/lib/`: the libraries `libncurses.so.6.0` and `libreadline.so.7.0`, and the VICE data files for the C64DTV and for the disk drives

**System entry.** The new system is called C64DTV (internal name `c64dtv`). Its ROM path is `/recalbox/share/roms/c64dtv/`, it accepts `.bin`, `.prg` and `.d64` files, it uses the theme `c64dtv`, and it starts games with `/usr/bin/scripts/dtv64.sh %ROM%`.

**Start script.** `dtv64.sh` looks at the extension of the game file:

- `.bin` (2 MB DTV flash image, ROM mode): `x64dtv` starts with the settings `dtv64bin.conf`, and the file is used as the DTV ROM. The ROM of the DTV usually holds several games.
- `.prg` or `.d64` (single-game mode): if the file `/recalbox/share/bios/dtvloader.rom` exists, `x64dtv` starts with `dtv64enh.conf`, uses this file as the DTV ROM and loads the game. Otherwise it starts with `dtv64prg.conf` and the built-in ROM.

In all cases, the script points the SDL video drivers to the OpenGL ES library of the Pi (`/usr/lib/libGLESv2.so`).

**Emulator settings.** The `.conf` files select DTV revision 2, ALSA sound and a custom output size of 720 x 446 in a 1920 x 1080 window. For `.prg` and `.d64` files, autostart is switched on with a delay setting of 15 (`AutostartDelay=15`).

**Controller mapping.** The mapping is written for a Microsoft Xbox 360 pad, according to the comments in `dtv64binjoy.conf`:

| Control | Function |
|---|---|
| Analog stick and D-pad | Joystick (marked as C64 joystick port 2 in the comments) |
| A | Left fire button |
| B | Right fire button, mapped to the key F7 |
| X | DTV button A, mapped to F1 |
| Y | DTV button B, mapped to DEL |
| LB | DTV button C, mapped to RETURN |
| RB | DTV button D, mapped to cursor right |
| Back and the button `hb` | Quit emulator |
| Start | `.bin` (ROM mode): soft reset; `.prg` and `.d64` (single-game mode): quit emulator |

In ROM mode, the ROM usually holds several games, so a soft reset brings you back to the built-in game menu of the DTV. In single-game mode, a soft reset makes no sense, so the emulation ends instead.

**Theme.** I drew the SVG graphics of the theme `c64dtv` myself: a logo plate with the text "Commodore 64 DTV" and a picture of a TV with the DTV joystick. The pixel figures on the TV screen are modelled on game characters, so the console picture is not part of this repository. `custom.xml` adds an info page with data about the system (manufacturer, year 2004, processor, memory and resolution) in the blue tones of the C64. I compiled all these data myself.


<details>
<summary>Installation steps / Installationsschritte (from the ReadMe in the archive and the forum post of 2018-05-12, shortened / aus der ReadMe im Archiv und dem Forenbeitrag vom 2018-05-12, gekürzt)</summary>

For a freshly installed Recalbox 18.04.20, with WinSCP (copying) and PuTTY (commands). Login for PuTTY is `recalboxroot`, on Batocera `linux`.

1. Stop EmulationStation: `/etc/init.d/S31emulationstation stop`
2. Make the system writable: `mount -o remount,rw /`
3. Copy the `c64dtv` theme directory from the archive to `/etc/emulationstation/themes/recalbox-next` (for the old theme and for Batocera, take `themes/recalbox` instead). The archive in its current state contains only `themes/recalbox`.
4. Set all files in the new directory to attribute 0755.
5. Copy the text of `add2_es_systems.cfg.txt` into `/etc/emulationstation/es_systems.cfg`, in the line after `<systemList>`, and save. The new menu entry now exists. The ReadMe adds that at this point only the logo text is visible and no console picture yet.
6. Copy the `c64dtv` ROM directory from the archive to `/recalbox/share/roms`. Optionally, a file with an alternative boot screen (`dtvloader.rom`) can be copied to `/recalbox/share/bios`; it is not needed.
7. Copy the `x64dtv` binary and the `scripts` directory from the archive to `/usr/bin`.
8. Set all files there to attribute 0755, including the binary.
9. Copy the required libraries and the `vice` directory from the archive to `/usr/lib`.
10. Set all files there to attribute 0755, including `libncurses.so.6.0` and `libreadline.so.7.0`.
11. In PuTTY, go to `/usr/lib`.
12. Create the links:
    - `ln -f -b -s libncurses.so.6.0 libncurses.so.6`
    - `ln -f -b -s libreadline.so.7.0 libreadline.so.7`
13. Restart the system with `reboot`.

**Batocera only:** before the reboot, save the overlay with `/recalbox/scripts/recalbox-save-overlay.sh`.

</details>

<!-- TODO: Das finale Archiv reicht der Autor nach. Danach abgleichen: Theme `recalbox-next` (ReadMe) gegen `themes/recalbox` (Archiv), `start.sh` (Thread) gegen `dtv64.sh`, `dtvloader.rom`. -->

### Features

- The C64 DTV as a new gaming system in the EmulationStation menu of Recalbox and Batocera
- No keyboard needed: all functions are mapped to the controller
- Based on the VICE emulator `x64dtv`, with a DTV kernal built in, so no BIOS files are needed
- Supports DTV flash images (`.BIN`, 2 MB), single programs (`.PRG`) and disk images (`.D64`)
- Controller mapping for an Xbox 360 pad: joystick, two fire buttons, four DTV buttons, quit and reset
- An EmulationStation theme with a logo and a console picture (SVG graphics)
- A sample demo from the DTV scene is included
- Optional `dtvloader.rom` for customised welcome screens

### Requirements

- A Raspberry Pi with Recalbox (the install instructions are for a fresh Recalbox 18.04.20) or Batocera
- A PC with WinSCP and PuTTY, as used in the install instructions
- No BIOS files (optional: `dtvloader.rom`)
- At that time, Recalbox had no support for the Raspberry Pi 3 B+ (statement of 2018-05-06), while Batocera did

### Installation and Usage

With current versions of Recalbox and Batocera, this installation is no longer needed, because the DTV emulation is built in. The steps are kept as a record. They are in the details block above. For the first start, the add-on's DTV64 system appears as a new entry in EmulationStation, and games are placed in the ROM directory of the new system. <!-- TODO: Wo genau liegen die Spiele (Pfad im ROM-Verzeichnis, vermutlich /recalbox/share/roms/c64dtv)? Bestätigen. -->

### Known Limitations

- The add-on is obsolete. The DTV emulation has been part of Recalbox and Batocera for many versions.
- The first archive did not include the binary `x64dtv`, which caused a black screen on Recalbox. The updated user archive of 2018-05-12 includes it.
- Recalbox and Batocera differ more than I had expected, so the steps for Batocera have extra points (such as saving the overlay).
- The install instructions are for Recalbox 18.04.20 of that time. It is not maintained for current versions. Tested systems: Secamfr, Raspberry Pi 3 with the latest Recalbox of May 2018 (first without success, later positive feedback); me, Batocera on a Raspberry Pi 3 B+ and a Recalbox test image (hardware *zu ergänzen / to be added*).
- The controller mapping is written for an Xbox 360 pad. Other controllers are not documented.
- The download links in the thread (Zippyshare) may not work any more.

### Version History

| Date | Notes |
|------|-------|
| 2018-05-05 | First archive: scripts and configuration files for the DTV64 system, sample demo "Misery III" |
| 2018-05-05 | Binary `x64dtv` posted separately as a fix for a missing binary |
| 2018-05-12 | Updated user archive with the binary, the libraries and new install instructions (Recalbox 18.04.20, Batocera) |
| 2018-06-10 (file date) | State of the archive as provided: ReadMe of 2018-05-12, scripts of 2018-05-05, `console.svg` of 2018-06-10 |


---

## Deutsch

### Übersicht

Das DTV64 Add-on bringt den C64 Direct-to-TV als neues System in die Raspberry-Pi-Spieledistributionen Recalbox und Batocera. Es besteht aus Skripten und Konfigurationsdateien, einem EmulationStation-Theme mit SVG-Grafiken für den neuen Menüeintrag, dem Emulator-Binary `x64dtv` aus VICE mit den benötigten Bibliotheken und einer Beispiel-Demo. Anders als das C64-Computersystem in Recalbox braucht es keine Tastatur, weil alle Funktionen auf dem Controller liegen.

Das Add-on erschien am 5. Mai 2018 im Recalbox-Forum unter dem Titel „C64DTV (Direct 2 TV) Emulation -AddOn-“ und wurde in den folgenden Tagen mehrfach aktualisiert. Heute ist es überholt: Die Entwickler von Recalbox und Batocera haben die Idee aufgegriffen und die Emulation eingebaut, sie ist seit vielen Versionen Bestandteil beider Distributionen.

### Warum es entstand

Als ich für meinen Sohn Recalbox und Batocera aufgesetzt habe, fiel mir auf, dass es keine Emulation des DTV64 und der CD32 gab. <!-- TODO: Bestätigen, dass der Hinweis auf den Sohn (ohne Namen) so auf die Seite darf. --> Beides sind Abwandlungen von vollwertigen Computern, kommen aber ohne Tastatur aus. Die Bedienung des DTV64 nur mit einem Joystick hat mich dazu inspiriert, ihn als Emulationsgrundlage zu verwenden, weil eine Spieledistribution ebenfalls ohne Tastatur auskommen muss.

Statt komplizierter Skripte für jedes einzelne Spiel habe ich das Problem auf die Ebene des emulierten Systems heruntergebrochen. Dort hatte die Community schon längst angepasste ROMs (DTV64) und CDs mit guten WHDLoad-Skripten (CD32, siehe [CD32 Add-on](../cd32addon/)) erstellt. So hat sich das Problem der fehlenden Tastatur in nichts aufgelöst.

Meine Add-ons waren im Grunde nur dazu da, den Entwicklern die Augen zu öffnen, weil sie sich irgendwie in die Computer-Emulation verbissen hatten. Im Forum habe ich dieses mit den Worten „5 minutes for a new gaming system“ vorgestellt. <!-- TODO: Bestätigen, dass dieser Satz so (sinngemäß) auf die Seite darf. -->

### Hintergrund

Der C64 DTV ist ein Joystick mit eingebautem C64 und Spielen. An einem echten habe ich in [DTV64 Modding](../dtv64mod/) gearbeitet. Recalbox hatte bereits einen C64 als Computersystem, und das braucht eine Tastatur. Der DTV braucht keine. Sein Flash-ROM enthält in der Regel mehrere Spiele, und die Community hatte dafür schon angepasste ROMs erstellt. Das Add-on kann ein solches ROM-Image (ROM-Betrieb) oder ein einzelnes Programm (Einzelspielbetrieb) starten.

Recalbox und Batocera sind verwandte Distributionen, aber nicht dasselbe. Ich bin zuerst davon ausgegangen, dass die benötigten Binaries in Recalbox enthalten sind, weil ich vorher mit Batocera gearbeitet hatte, wo sie es sind. Das war falsch, und die Unterschiede zwischen Recalbox und Batocera waren größer, als ich erwartet hatte.

### Projektgeschichte

Am 5. Mai 2018 habe ich den Thread im Recalbox-Forum eröffnet und ein Archiv mit Skripten und Konfigurationsdateien für das DTV64-System eingestellt, zusammen mit einer Beispiel-Demo aus der Szene, „Misery III“ von Tristar & Red Sector Inc. Ich schrieb, dass keine Binaries nötig sind, weil alles bereits in Recalbox enthalten sei. <!-- TODO: Der erste Beitrag (am 2018-05-12 von Substring wegen des Archiv-Links bearbeitet) sagt weiter "keine Binaries nötig", die spätere Installationsanleitung kopiert aber `x64dtv` und Bibliotheken. Nicht angeglichen, bitte prüfen. -->

Am selben Tag probierte Secamfr es auf einem Raspberry Pi 3 mit dem neuesten Recalbox aus und bekam einen schwarzen Bildschirm, bevor es zu EmulationStation zurückging. Das Binary `x64dtv` fehlte in Recalbox. Ich stellte das Binary zum Download ein, aber es lief weiterhin nicht. Am 6. Mai 2018 schrieb ich, dass ich Batocera auf einem Raspberry Pi 3 B+ nutze, weil es meine neuere Hardware unterstützt, und dass Recalbox dafür keine Unterstützung hatte. Ich fand einen Recalbox-Thread zu C64-Problemen und wollte mich abends hineinarbeiten.

Am 10. Mai 2018 hatte ich das Problem gefunden, und das Add-on lief auf meinem Test-Image. Ich bot Secamfr ein privates Testarchiv an, um den Fehler nicht zu wiederholen. Am 12. Mai 2018 stellte ich ein aktualisiertes User-Archiv mit neuer Installationsanleitung ein (WinSCP und PuTTY, für ein frisch installiertes Recalbox 18.04.20, mit zusätzlichen Schritten für Batocera), das das Binary und die Bibliotheken enthält. Am 13. Mai 2018 bedankte ich mich bei Substring für die Aktualisierung des Archiv-Links im ersten Beitrag und bat um Kommentare. Secamfr antwortete, dass es nun mehr Commodore auf Recalbox gibt.

Am 18. Mai 2018 veröffentlichte Secamfr Add-ons für den VIC-20 und am 19. Mai 2018 für den Commodore Plus/4 und C16, beide auf meinem Add-on aufbauend. Gaetan fragte am 20. Mai 2018, ob sich diese Add-ons in Recalbox integrieren ließen. Ich antwortete am 21. Mai 2018, dass es mir egal ist und vom Recalbox-Team abhängt. Gaetan schlug vor, Substring zu fragen. Die zweite Seite des Threads ist nicht mehr auffindbar.

Am 23. Juni 2018 habe ich den Thread zu [PiGRRL](../pigrrl/) eröffnet, meinem Handheld-Projekt. Am 9. Januar 2019 schrieb ich dort, dass ich den SPI-Treiber für das Display und zwei Add-ons ergänzt hatte: das C64DTV-Add-on auf Basis von VICE und ein Amiga-CD32-Add-on auf Basis von UAE4ARM (siehe [CD32 Add-on](../cd32addon/)).

Die Entwickler von Recalbox und Batocera haben die Idee recht schnell aufgegriffen und eingebaut. Seit vielen Versionen ist die DTV-Emulation Bestandteil beider Distributionen, mein Add-on ist also schon lange überholt.

### Technische Beschreibung

Das Archiv `dtv64-addon` hat dieselbe Verzeichnisstruktur wie das Zielsystem, seine Verzeichnisse werden also einzeln auf den Pi kopiert:

- `DTV64_ReadMe.txt`: die Installationsanleitung (siehe unten)
- `etc/emulationstation/add2_es_systems.cfg.txt`: der Systemeintrag für `es_systems.cfg`
- `etc/emulationstation/themes/recalbox/c64dtv/`: das EmulationStation-Theme mit `theme.xml`, `custom.xml` und zwei SVG-Grafiken (`data/logo.svg` und `data/console.svg`)
- `recalbox/share/roms/c64dtv/`: das ROM-Verzeichnis mit der Beispiel-Demo
- `usr/bin/`: das Emulator-Binary `x64dtv` und das Verzeichnis `scripts/` mit dem Startskript `dtv64.sh` und sechs Konfigurationsdateien
- `usr/lib/`: die Bibliotheken `libncurses.so.6.0` und `libreadline.so.7.0` sowie die VICE-Datendateien für den C64DTV und für die Laufwerke

**Systemeintrag.** Das neue System heißt C64DTV (interner Name `c64dtv`). Sein ROM-Pfad ist `/recalbox/share/roms/c64dtv/`, es akzeptiert `.bin`-, `.prg`- und `.d64`-Dateien, es verwendet das Theme `c64dtv`, und es startet Spiele mit `/usr/bin/scripts/dtv64.sh %ROM%`.

**Startskript.** `dtv64.sh` schaut auf die Endung der Spieldatei:

- `.bin` (2-MB-DTV-Flash-Image, ROM-Betrieb): `x64dtv` startet mit den Einstellungen `dtv64bin.conf`, und die Datei wird als DTV-ROM verwendet. Das ROM des DTV enthält in der Regel mehrere Spiele.
- `.prg` oder `.d64` (Einzelspielbetrieb): Gibt es die Datei `/recalbox/share/bios/dtvloader.rom`, startet `x64dtv` mit `dtv64enh.conf`, verwendet diese Datei als DTV-ROM und lädt das Spiel. Sonst startet es mit `dtv64prg.conf` und dem eingebauten ROM.

In allen Fällen setzt das Skript die SDL-Videotreiber auf die OpenGL-ES-Bibliothek des Pi (`/usr/lib/libGLESv2.so`).

**Emulator-Einstellungen.** Die `.conf`-Dateien wählen DTV-Revision 2, ALSA-Sound und eine eigene Ausgabegröße von 720 x 446 in einem Fenster von 1920 x 1080. Für `.prg`- und `.d64`-Dateien ist der Autostart mit einer Verzögerung von 15 (`AutostartDelay=15`) eingeschaltet.

**Controller-Belegung.** Die Belegung ist laut den Kommentaren in `dtv64binjoy.conf` für ein Microsoft-Xbox-360-Pad geschrieben:

| Bedienelement | Funktion |
|---|---|
| Analogstick und Steuerkreuz | Joystick (in den Kommentaren als C64-Joystickport 2 bezeichnet) |
| A | Linker Feuerknopf |
| B | Rechter Feuerknopf, auf die Taste F7 gelegt |
| X | DTV-Taste A, auf F1 gelegt |
| Y | DTV-Taste B, auf DEL gelegt |
| LB | DTV-Taste C, auf RETURN gelegt |
| RB | DTV-Taste D, auf Cursor rechts gelegt |
| Back und der Knopf `hb` | Emulator beenden |
| Start | `.bin` (ROM-Betrieb): Soft-Reset; `.prg` und `.d64` (Einzelspielbetrieb): Emulator beenden |

Im ROM-Betrieb enthält das ROM in der Regel mehrere Spiele, ein Soft-Reset führt also zurück ins eingebaute Spielemenü des DTV. Im Einzelspielbetrieb ergibt ein Soft-Reset keinen Sinn, deshalb endet stattdessen die Emulation.

**Theme.** Die SVG-Grafiken des Themes `c64dtv` habe ich selbst gezeichnet: eine Logo-Plakette mit dem Text „Commodore 64 DTV“ und das Bild eines Fernsehers mit dem DTV-Joystick. Die Pixelfiguren auf dem Bildschirm sind Spielfiguren nachempfunden, deshalb gehört das Konsolenbild nicht in dieses Repo. `custom.xml` ergänzt eine Infoseite mit Angaben zum System (Hersteller, Jahr 2004, Prozessor, Speicher und Auflösung) in den Blautönen des C64. Alle diese Daten habe ich selbst zusammengesucht.


<details>
<summary>Installationsschritte / Installation steps (aus der ReadMe im Archiv und dem Forenbeitrag vom 2018-05-12, gekürzt / from the ReadMe in the archive and the forum post of 2018-05-12, shortened)</summary>

Für ein frisch installiertes Recalbox 18.04.20, mit WinSCP (Kopieren) und PuTTY (Befehle). Der Login für PuTTY ist `recalboxroot`, bei Batocera `linux`.

1. EmulationStation anhalten: `/etc/init.d/S31emulationstation stop`
2. Das System beschreibbar machen: `mount -o remount,rw /`
3. Das Theme-Verzeichnis `c64dtv` aus dem Archiv nach `/etc/emulationstation/themes/recalbox-next` kopieren (für das alte Theme und für Batocera stattdessen `themes/recalbox` nehmen). Das Archiv enthält in seinem jetzigen Stand nur `themes/recalbox`.
4. Alle Dateien im neuen Verzeichnis auf das Attribut 0755 setzen.
5. Den Text von `add2_es_systems.cfg.txt` in `/etc/emulationstation/es_systems.cfg` einfügen, in die Zeile nach `<systemList>`, und speichern. Der neue Menüeintrag existiert jetzt. Die ReadMe ergänzt, dass an dieser Stelle nur der Logo-Text zu sehen ist und noch kein Konsolenbild.
6. Das ROM-Verzeichnis `c64dtv` aus dem Archiv nach `/recalbox/share/roms` kopieren. Optional lässt sich eine Datei mit einem alternativen Startbildschirm (`dtvloader.rom`) nach `/recalbox/share/bios` kopieren; sie wird nicht gebraucht.
7. Das Binary `x64dtv` und das Verzeichnis `scripts` aus dem Archiv nach `/usr/bin` kopieren.
8. Alle Dateien dort auf das Attribut 0755 setzen, auch das Binary.
9. Die benötigten Bibliotheken und das Verzeichnis `vice` aus dem Archiv nach `/usr/lib` kopieren.
10. Alle Dateien dort auf das Attribut 0755 setzen, auch `libncurses.so.6.0` und `libreadline.so.7.0`.
11. In PuTTY nach `/usr/lib` wechseln.
12. Die Links anlegen:
    - `ln -f -b -s libncurses.so.6.0 libncurses.so.6`
    - `ln -f -b -s libreadline.so.7.0 libreadline.so.7`
13. Das System mit `reboot` neu starten.

**Nur Batocera:** vor dem Neustart das Overlay sichern mit `/recalbox/scripts/recalbox-save-overlay.sh`.

</details>

### Funktionen

- Der C64 DTV als neues Spielsystem im EmulationStation-Menü von Recalbox und Batocera
- Keine Tastatur nötig: Alle Funktionen liegen auf dem Controller
- Auf Basis des VICE-Emulators `x64dtv`, mit eingebautem DTV-Kernal, daher keine BIOS-Dateien nötig
- Unterstützt DTV-Flash-Images (`.BIN`, 2 MB), Einzelprogramme (`.PRG`) und Diskimages (`.D64`)
- Controller-Belegung für ein Xbox-360-Pad: Joystick, zwei Feuerknöpfe, vier DTV-Tasten, Beenden und Reset
- Ein EmulationStation-Theme mit Logo und Konsolenbild (SVG-Grafiken)
- Eine Beispiel-Demo aus der DTV-Szene liegt bei
- Optional `dtvloader.rom` für angepasste Willkommensbildschirme

### Voraussetzungen

- Ein Raspberry Pi mit Recalbox (die Installationsanleitung gilt für ein frisches Recalbox 18.04.20) oder Batocera
- Ein PC mit WinSCP und PuTTY, wie in der Installationsanleitung verwendet
- Keine BIOS-Dateien (optional: `dtvloader.rom`)
- Recalbox hatte damals keine Unterstützung für den Raspberry Pi 3 B+ (Aussage vom 2018-05-06), Batocera schon

### Installation und Verwendung

Mit aktuellen Versionen von Recalbox und Batocera ist diese Installation nicht mehr nötig, weil die DTV-Emulation eingebaut ist. Die Schritte bleiben als Dokumentation erhalten. Sie stehen oben im Detail-Block. Beim ersten Start erscheint das DTV64-System des Add-ons als neuer Eintrag in EmulationStation, und die Spiele kommen ins ROM-Verzeichnis des neuen Systems. <!-- TODO: Wo genau liegen die Spiele (Pfad im ROM-Verzeichnis, vermutlich /recalbox/share/roms/c64dtv)? Bestätigen. -->

### Bekannte Einschränkungen

- Das Add-on ist überholt. Die DTV-Emulation ist seit vielen Versionen Bestandteil von Recalbox und Batocera.
- Das erste Archiv enthielt das Binary `x64dtv` nicht, was unter Recalbox zu einem schwarzen Bildschirm führte. Das aktualisierte User-Archiv vom 2018-05-12 enthält es.
- Recalbox und Batocera unterscheiden sich stärker, als ich erwartet hatte, deshalb haben die Schritte für Batocera zusätzliche Punkte (etwa das Sichern des Overlays).
- Die Installationsanleitung gilt für das damalige Recalbox 18.04.20. Es wird für aktuelle Versionen nicht gepflegt. Getestete Systeme: Secamfr, Raspberry Pi 3 mit dem neuesten Recalbox vom Mai 2018 (zuerst ohne Erfolg, später positive Rückmeldung); ich, Batocera auf einem Raspberry Pi 3 B+ und ein Recalbox-Test-Image (Hardware *zu ergänzen / to be added*).
- Die Controller-Belegung ist für ein Xbox-360-Pad geschrieben. Andere Controller sind nicht dokumentiert.
- Die Download-Links im Thread (Zippyshare) funktionieren möglicherweise nicht mehr.

### Versionsgeschichte

| Datum | Beschreibung |
|-------|--------------|
| 2018-05-05 | Erstes Archiv: Skripte und Konfigurationsdateien für das DTV64-System, Beispiel-Demo „Misery III“ |
| 2018-05-05 | Binary `x64dtv` separat als Fix für ein fehlendes Binary eingestellt |
| 2018-05-12 | Aktualisiertes User-Archiv mit dem Binary, den Bibliotheken und neuer Installationsanleitung (Recalbox 18.04.20, Batocera) |
| 2018-06-10 (Dateidatum) | Stand des Archivs wie bereitgestellt: ReadMe vom 2018-05-12, Skripte vom 2018-05-05, `console.svg` vom 2018-06-10 |

---

## Gallery / Galerie

### Screenshots

<!-- TODO: Der erste Beitrag im Thread enthält ein Bild, das beim Speichern der Seite nicht mitgekommen ist (und ein YouTube-Video, Inhalt nicht geprüft). Bild nachreichen, falls es von dir stammt, dazu Screenshots des DTV64-Menüeintrags in EmulationStation. Das Konsolenbild `console.svg` kommt wegen der nachempfundenen Spielfiguren nicht ins Repo. Ablage in images/, Bildunterschrift mit Was und Jahr. -->

### Photos / Fotos

<!-- TODO (optional): Foto des Add-ons im Einsatz (Raspberry Pi mit Fernseher oder PiGRRL). -->

---

## Downloads

| File / Datei | Version | Date / Datum | Source / Quelle |
|---|---|---|---|
| `dtv64-addon` (final archive / finales Archiv) | – | *zu ergänzen / to be added* | Provided by the author later / Vom Autor nachgereicht |

<!-- TODO: Das finale Archiv reicht der Autor nach. Fragwürdige Teile kommen nicht ins Repo (fremde Bilder wie das Verpackungsfoto und das Bierfoto im ROM-Ordner, Commodore-ROMs in `usr/lib/vice`, die Demo "Misery III", das Konsolenbild `console.svg`). Offen: Soll das Binary aus Batocera mit ins Archiv (Lizenz prüfen) oder wird auf Batocera/VICE verwiesen? Die Zippyshare-Links aus dem Thread sind nicht geprüft. -->

---

## References / Quellen

- Recalbox forum, thread "C64DTV (Direct 2 TV) Emulation -AddOn-", started by me on 2018-05-05 (the second page can no longer be found): <https://forum.recalbox.com/topic/14042/c64dtv-direct-2-tv-emulation-addon>; archived copy in the Internet Archive: <https://web.archive.org/web/20210422030033/https://forum.recalbox.com/topic/14042/c64dtv-direct-2-tv-emulation-addon> / Recalbox-Forum, Thread „C64DTV (Direct 2 TV) Emulation -AddOn-“, von mir begonnen am 2018-05-05 (die zweite Seite ist nicht mehr auffindbar); archivierte Kopie im Internet Archive
- Recalbox forum, thread "PiGRRL (ZeroW)", started by me on 2018-06-23, with my post of 2019-01-09 about the two add-ons: <https://forum.recalbox.com/topic/14483/pigrrl-zerow> / Recalbox-Forum, Thread „PiGRRL (ZeroW)“, von mir begonnen am 2018-06-23, mit meinem Beitrag vom 2019-01-09 zu den beiden Add-ons
- Recalbox forum, thread "c64 problem on 4.1.0 unstable", named in my post of 2018-05-06: <https://forum.recalbox.com/topic/6443/c64-problem-on-4-1-0-unstable> / Recalbox-Forum, Thread „c64 problem on 4.1.0 unstable“, in meinem Beitrag vom 2018-05-06 genannt
- C64 Direct-to-TV, Wikipedia, linked in my first post: <https://en.wikipedia.org/wiki/C64_Direct-to-TV> / C64 Direct-to-TV, Wikipedia, in meinem ersten Beitrag verlinkt
- "Misery III" by Tristar & Red Sector Inc., Pouet: <http://www.pouet.net/prod.php?which=53941> / „Misery III“ von Tristar & Red Sector Inc., Pouet

<!-- TODO: Links nicht geprüft (forum.recalbox.com und web.archive.org waren von hier aus nicht abrufbar, die Texte wurden vom Autor als gespeicherte Seiten bereitgestellt; gespeicherte Kopie vom 2022-06-28). -->

---

## Notes / Hinweise

**EN:** Thanks to Secamfr for testing the add-on and for the VIC-20 and Plus/4/C16 add-ons built on it, to Gaetan for the suggestions, and to Substring for updating the archive link in the first post. The sample demo "Misery III" is by Tristar & Red Sector Inc.

**DE:** Dank an Secamfr für das Testen des Add-ons und für die darauf aufbauenden Add-ons für VIC-20 und Plus/4/C16, an Gaetan für die Anregungen und an Substring für die Aktualisierung des Archiv-Links im ersten Beitrag. Die Beispiel-Demo „Misery III“ stammt von Tristar & Red Sector Inc.

<!-- TODO: Dankesliste bestätigen. -->

---

<sub>Project page last updated / Seite zuletzt aktualisiert: 2026-12-17</sub>
