# GBreak / Removes the G-REX graphics patches so that OpenPCI drivers can take over

> **EN:** GBreak is a small tool for Amiga 1200 and 4000 systems with a G-REX PCI bridge. It undoes the changes the G-REX firmware makes at power-on for some graphics cards, so that the card can be used under Picasso96 or in AmigaDOS without the slowdown caused by the firmware.
>
> **DE:** GBreak ist ein kleines Werkzeug für Amiga-1200- und -4000-Systeme mit G-REX-PCI-Bridge. Es macht die Änderungen rückgängig, die die G-REX-Firmware beim Einschalten für einige Grafikkarten vornimmt, damit sich die Karte unter Picasso96 oder im AmigaDOS ohne die Bremse durch die Firmware verwenden lässt.

## Release Information / Eckdaten

| | |
|---|---|
| **Project start / Projektbeginn** | 2015-01 |
| **First release / Erste Veröffentlichung** | 2015-01-21 (source code as attachment to a post in the A1K forum / Quelltext als Anhang zu einem Beitrag im A1K-Forum) |
| **Latest version / Aktuelle Version** | 1.1 (2026-12, corrected version for this archive, not assembled and not tested / korrigierte Fassung für dieses Archiv, nicht assembliert und nicht getestet) |
| **Platform / Plattform** | Amiga 1200 / 4000 with G-REX, openpci.library V2+, graphics.library V39+ |
| **Type / Art** | Software |
| **Status** | Nicht abgeschlossenes Experiment / Unfinished experiment |
| **Distribution / Verbreitung** | A1K forum (attachments to posts), GitHub (this archive) / A1K-Forum (Beitragsanhänge), GitHub (dieses Archiv) |
| **License / Lizenz** | frei verfügbar / freely available |
| **Also known as / Auch bekannt als** | gBreak (spelling in the source code and in the forum posts); GREX BREAKER (name in the source code header) |
| **Related projects / Verwandte Projekte** | [Radeon](../radeon/) (also an OpenPCI project / ebenfalls ein OpenPCI-Projekt) |

---

## English

### Overview

GBreak is a small assembler program for Amiga 1200 and Amiga 4000 systems that use a G-REX, a PCI bridge (there are the G-REX 1200 and the G-REX 4000). The G-REX firmware recognises some graphics cards at power-on and changes graphics.library for them. GBreak looks for such a card and puts nine graphics.library functions back to the routines that were in place before the firmware patched them. After that, the card can be used with an OpenPCI driver under Picasso96. The source code covers Permedia and 3dfx Voodoo cards. GBreak changes the running system, so multitasking can stay active. In my tests the text output became noticeably faster. In October 2026 I posted a cleaned-up source version 1.0 in the A1K forum, and in December 2026 I prepared a corrected version 1.1 for this archive.

### Why it was made

The G-REX firmware recognises some graphics cards at power-on and activates them in a simple framebuffer mode. It copies the Amiga screen into this framebuffer. An Amiga with a monitor on the graphics card then has access to the boot menu and to the simple NTSC/PAL mode. The price is that graphics cards cannot be initialised in a uniform way on different PCI bridges, and that the firmware slows the computer down massively as long as the framebuffer copies the chipset output. GBreak makes the starting situation uniform again and undoes the firmware changes.

GBreak was more or less a development tool: it let me use the G-REX under Picasso96 together with a Voodoo and a Permedia 2 card. The question behind it was how OpenPCI can initialise different PCI bridges and graphics cards in the same way. It has a second use: whoever wants to work smoothly in AmigaDOS without Workbench (NoStartup) gets rid of the slowdown. At the time I also integrated the function into the OpenGFX driver; the tool then became obsolete. It is an own development and a quick workaround, not a driver. I called it "very unclean" myself in the forum, because it patches the system while it is running. I also see it as documentation: such hints about the G-REX are hard to find elsewhere. In the overview, the project is listed as a compatibility experiment for G-REX systems.

### Background

While programming OpenPCI drivers I had the pleasure of experimenting with Alexco's A4000PPC. There I noticed the following changes by the G-REX firmware:

- It stores the original function addresses in front of the routines it patches into graphics.library.
- It puts a semaphore (a message port) named "BootVGA rendezvous" into the system. This makes it possible to see whether the early graphics output is still active.
- On PC systems, the first graphics card has the class code `$00030000` and the second one `$00038000`. The G-REX firmware sets the cards it activates early to `$00038000`. This can perhaps be interpreted as the firmware developers seeing the Amiga chipset as the "first" graphics system. GBreak sets the value for the first PCI graphics card, `$00030000`, again.

Which cards the firmware puts into class `$00038000` is not fully clear: the source looks for Voodoo cards in class `$00030000`, and which Voodoo variants the firmware handles is open as well. I think this riddle cannot be solved with certainty without reverse engineering of the firmware.

I also collected a few register accesses of the G-REX (PCI bus reset, interrupt, byte order). They never made it into GBreak, because the tool became obsolete with the graphics driver. They are listed in the Technical Description.

### Project History

I wrote GBreak in January 2015 on Alexco's A4000PPC from the A1K forum, a very nice loan that gave me the chance to work with the G-REX. The copyright line in the source code says 2015, and the version number was 0.9. I tested it with a CyberStorm PPC and a G-REX 4000, using Voodoo and Permedia graphics cards. I never had a G-REX 1200 to test with.

On 21 January 2015 I posted it in the A1K forum, in the thread "I WANT YOU FOR OPENPCI!" (page 9, post #168), together with the source code as an attachment. I wrote there that it patches the running system, that the OpenPCI Permedia driver can be started on the G-REX with it, and that it can also be used to stop the slow Shell output.

On 24 January 2015 I reported in the same thread (post #169) that the next problem was solved. Until then I did not know how to tell whether the early graphics output had already been switched off, which matters with two graphics cards in the computer, because the system would crash otherwise. The semaphore of the firmware gave the answer. I described the planned procedure (see Technical Description).

On 17 October 2026, eleven years later, I posted version 1.0 in the same thread (post #189). It was an attempt at a more readable version of 0.9. I neither assembled nor tested it, and the step that sets the class code back got lost. In an accompanying post the same day (#191) I explained what the tool was for and added a few G-REX register accesses and an unfinished idea for protecting GBreak against MorphOS.

In December 2026 I prepared version 1.1 for this archive. It corrects the wrong designations (also in 0.9 and 1.0), brings back the class-code step, and builds in the semaphore check from 2015 and the MorphOS guard. It has not been assembled or tested, and I cannot test it: I have no G-REX hardware, because Alexco's computer was only a temporary loan.

### Technical Description

The following description is based on the source code of version 0.9 (68k assembler). GBreak does not stay resident: it runs once, changes the system and exits. It can be started from the Shell or from Workbench; it does not read any command-line options.

1. **Opening the libraries.** GBreak opens openpci.library (V2 or higher) and graphics.library (V39 or higher). If one of them cannot be opened, it ends with return code 5.
2. **Detecting the G-REX.** It asks openpci.library for the bus type. Only the values `$08` (G-REX 1200) and `$10` (G-REX 4000) lead to further steps; with any other value GBreak ends without changing anything.
3. **Permedia on the G-REX.** GBreak searches for a PCI device of class `$00038000`. If it is a Permedia (IDs below), GBreak sets the class code of this device in the device structure of openpci.library back to `$00030000`, the value of the first PCI graphics card, and continues with step 5. The jump label in the source for this step is `found_bootvga`.
4. **Other graphics cards.** Otherwise GBreak searches for a device of class `$00030000`. It continues only if it is a 3dfx card with one of the device IDs below; otherwise it ends. In this branch it does not change the class code.
5. **Restoring graphics.library.** For each of nine functions, GBreak reads the address of the routine that the G-REX firmware has installed from the jump vector. The firmware keeps the original address of the function four bytes in front of that routine. GBreak reads it there and installs it again with `SetFunction`.

**Version 1.0.** The cleaned-up source of version 1.0 has named constants, one macro for restoring the nine vectors and a header that lists the supported hardware: G-REX 1200 (and BlizzardVisionPPC), G-REX 4000 (and CyberVisionPPC), Permedia 2 (and CVision/BVision) and 3dfx Voodoo cards. The names in brackets refer to the graphics cards CyberVisionPPC and BVisionPPC, which were designed directly for the expansion slot of the CyberStorm MK3 and the CyberStorm PPC; technically each is a PCI bridge with one slot and a Permedia 2 card. It makes the same bus, class and ID checks and restores the same nine functions. The step that sets the class code back to `$00030000` (step 3 above) is missing in the 1.0 listing. The listing has not been assembled or tested; its `INCLUDE` line is commented out.

**Version 1.1.** Version 1.1 is the corrected and complete version. It restores the class-code step and uses correct designations. It reloads `a1` before every `SetFunction` call, because `a1` is a scratch register, and it closes the libraries on every exit path. It also adds three things from my notes:

- **Semaphore check.** 1.1 only acts while the semaphore "BootVGA rendezvous" exists. After restoring the nine functions it removes the semaphore. A second start therefore finds nothing to undo and does nothing.
- **MorphOS guard.** If a resident module "MorphOS" exists, 1.1 does nothing.
- **Procedure of 2015-01-24.** 1.1 implements steps 1 to 5 of the sequence below. Steps 6 and 7 (PCI ROM copy) are not implemented.

**Procedure described in the forum on 2015-01-24.** In the second post I described the following sequence:

1. Find openpci.library
2. Identify the bridge
3. Is it a G-REX?
4. Is the semaphore present?
5. If yes, remove the semaphore and deactivate the patches
6. Map the PCI ROM into the memory window and make a copy
7. Re-enable the RAM and, if necessary, work with the ROM copy

**MorphOS protection.** In October 2026 I posted the start of a routine that was meant to harden GBreak against MorphOS, in case the computer boots from the same disk. It looks for a resident module "MorphOS" and exits if it finds one. Then it looks for the semaphore "BootVGA rendezvous" and exits if it does not find it. This is a niche solution for a very special case. Version 1.1 contains both checks.

<details>
<summary>PCI IDs checked by GBreak and the nine restored functions</summary>

The comments in the source code of version 0.9 and the constant names in version 1.0 contained some wrong designations. The code itself compares the values correctly; only the designations were wrong. The source files in this archive carry the corrected designations (each corrected comment names the original text). The right column shows the correct designation.

| Value | Designation in the original source | Correct designation |
|---|---|---|
| Bus type `$08` | G-REX 1200 | G-REX 1200 |
| Bus type `$10` | G-REX 4000 | G-REX 4000 |
| Vendor ID `$104c` | Texas Instruments | Texas Instruments |
| Device ID `$3d07` (with `$104c`) | Permedia2 | TVP4020 [Permedia 2] |
| Vendor ID `$3d3d` | **wrong:** Texas Instruments | 3Dlabs |
| Device ID `$0004` (with `$3d3d`) | **wrong:** Permedia2 | Permedia (first generation) |
| Vendor ID `$121a` | 3dfx Interactive | 3dfx Interactive |
| Device ID `$0005` | Voodoo3 | Voodoo3 |
| Device ID `$0003` | **wrong:** Voodoo4 | Voodoo Banshee |
| Device ID `$0009` | **incomplete:** Voodoo5 | Voodoo4 / Voodoo5 |

The designation for `$3d3d` comes from the marking of the chips: I did not know at the time that Permedia 2 chips were made by different manufacturers (keyword "3Dlabs Alliance"). How the error for `$0004` came about is unknown (typing error, or an error in the source I used).

| Function | Offset in graphics.library |
|---|---|
| BltBitMap | `-$1E` |
| BltTemplate | `-$24` |
| LoadView | `-$DE` |
| SetRast | `-$EA` |
| Draw | `-$F6` |
| RectFill | `-$132` |
| BltPattern | `-$138` |
| MoveSprite | `-$1AA` |
| EraseRect | `-$32A` |

</details>

<details>
<summary>G-REX register accesses (from my notes)</summary>

These accesses are not part of GBreak. I posted them in October 2026 as a small extra from my work with the G-REX. They apply to the G-REX 1200 and the G-REX 4000, and the two values for the PCI bus reset are written one after the other.

| Address | Value | Effect |
|---|---|---|
| `$00F60000` | `$02`, then `$82` | Reset PCI bus |
| `$FFFE0010` | `$00` / `$01` | Disable / enable interrupt |
| `$FFFE0000` | `$00` / `$02` | Little-endian mode / big-endian mode |

</details>

### Features

- Undoes the changes of the G-REX firmware to nine graphics.library functions
- Recognises the G-REX 1200 and the G-REX 4000
- Supports Permedia and 3dfx Voodoo cards (as covered by the source code)
- Makes the text output noticeably faster, also in AmigaDOS without Workbench (my observation)
- Works on the running system, from Shell or Workbench
- No command-line options
- Version 1.1: acts only while the semaphore "BootVGA rendezvous" exists, removes it afterwards and does nothing under MorphOS

### Requirements

- Amiga 1200 or Amiga 4000 with a G-REX
- openpci.library V2 or higher
- graphics.library V39 or higher (AmigaOS 3.0 or higher)
- A supported graphics card and its OpenPCI driver

Tested (version 0.9) on an Amiga 4000 with CyberStorm PPC and G-REX 4000, with Voodoo and Permedia graphics cards. The G-REX 1200 was never tested. I used Kickstart 3.1. The exact card models can no longer be determined. The Permedia driver I used later became the OpenGFX driver.

### Installation and Usage

Start GBreak from the Shell or from Workbench. It takes no parameters and shows no output. Without the Startup-Sequence (NoStartup in the boot menu) it can be started right away in AmigaDOS. The source files in the folder `src/` have to be assembled first; they need the include set mentioned in the file headers.

### Known Limitations

- GBreak patches the running system, which is why I called it "very unclean".
- It only does something on a G-REX and with the graphics cards covered by the source code; in all other cases it exits without a change.
- Versions 1.0 and 1.1 have not been assembled or tested. I cannot test 1.1 myself, because I have no G-REX hardware (Alexco's computer was a temporary loan). Version 1.0 is known to lack the class-code step.
- The code recognises the G-REX 1200, but this was never tested.
- This is an unfinished experiment. Without reverse engineering of the firmware, some questions stay open: which cards the firmware puts into class `$00038000`, and which further Voodoo variants it handles (so no further Voodoo IDs were added).
- It needs openpci.library. I considered a standalone version that works only with the firmware, to speed up the graphics output at simple DOS level. A TODO note in the source code of version 0.9 mentions this idea ("NON-OPCI-VERSION $FFFx0000"). The address probably pointed to the idea that the G-REX firmware builds entries similar to expansion ports for expansion.library, but I am no longer sure about that.
- With the graphics driver (OpenGFX) the tool became obsolete.

### Version History

| Version | Date | Notes |
|---------|------|-------|
| 0.9 | 2015-01 | Version number in the source code; posted in the A1K forum on 2015-01-21 |
| 1.0 | 2026-10-17 | Cleaned-up, more readable source version with named constants, a macro for restoring the vectors and a header listing the supported hardware; not assembled or tested; the class-code step of 0.9 is missing; posted in the A1K forum |
| 1.1 | 2026-12 | Corrected version for this archive: class-code step restored, correct designations, `a1` reloaded before every `SetFunction`, semaphore check and removal, MorphOS guard, libraries closed on every exit path; not assembled or tested |

---

## Deutsch

### Übersicht

GBreak ist ein kleines Assembler-Programm für Amiga-1200- und Amiga-4000-Systeme mit G-REX, einer PCI-Bridge (es gibt die G-REX 1200 und die G-REX 4000). Die G-REX-Firmware erkennt einige Grafikkarten beim Einschalten und verändert für sie die graphics.library. GBreak sucht eine solche Karte und setzt neun Funktionen der graphics.library auf die Routinen zurück, die vor dem Eingriff der Firmware galten. Danach lässt sich die Karte mit einem OpenPCI-Treiber unter Picasso96 verwenden. Der Quelltext deckt Permedia- und 3dfx-Voodoo-Karten ab. GBreak verändert das laufende System, Multitasking kann also aktiv bleiben. In meinen Tests wurde die Textausgabe deutlich spürbar schneller. Im Oktober 2026 habe ich im A1K-Forum eine aufgeräumte Quelltext-Fassung 1.0 veröffentlicht, und im Dezember 2026 habe ich für dieses Archiv eine korrigierte Version 1.1 vorbereitet.

### Warum es entstand

Die G-REX-Firmware erkennt einige Grafikkarten schon beim Einschalten und aktiviert sie in einem einfachen Framebuffer-Modus. Sie kopiert den Amiga-Bildschirm in diesen Framebuffer. Ein Amiga mit einem Monitor an der Grafikkarte hat dadurch Zugriff auf das Boot-Menü und den einfachen NTSC/PAL-Modus. Der Preis dafür: Grafikkarten lassen sich auf verschiedenen PCI-Bridges nicht einheitlich initialisieren, und die Firmware bremst den Rechner massiv aus, solange der Framebuffer die Chipset-Ausgabe abkupfert. GBreak stellt die Ausgangslage wieder einheitlich her und macht die Firmware-Änderungen rückgängig.

GBreak war mehr oder weniger ein Entwicklerwerkzeug: Ich konnte damit die G-REX unter Picasso96 auch mit einer Voodoo- und einer Permedia-2-Karte verwenden. Die Frage dahinter war, wie sich mit OpenPCI verschiedene PCI-Bridges und Grafikkarten einheitlich initialisieren lassen. Es hat einen zweiten Nutzen: Wer ohne Workbench flüssig im AmigaDOS (NoStartup) arbeiten will, wird die Bremse los. Damals habe ich die Funktion auch in den OpenGFX-Treiber integriert; das Tool wurde dadurch obsolet. Es ist eine Eigenentwicklung und ein schneller Behelf, kein Treiber. Im Forum nannte ich es selbst „sehr unsauber“, weil es das System im laufenden Betrieb patcht. Ich sehe es auch als Dokumentation: Solche Hinweise zur G-REX findet man sonst kaum. In der Übersicht ist das Projekt als Kompatibilitätsexperiment für G-REX-Systeme geführt.

### Hintergrund

Bei der Treiberprogrammierung mit OpenPCI hatte ich das Vergnügen, mit dem A4000PPC von Alexco zu experimentieren. Dabei sind mir folgende Änderungen der G-REX-Firmware aufgefallen:

- Sie legt die ursprünglichen Funktionsadressen vor den Routinen ab, die sie in die graphics.library einhängt.
- Sie legt eine Semaphore (einen Message-Port) mit dem Namen „BootVGA rendezvous“ im System an. Damit lässt sich erkennen, ob die frühe Grafikausgabe noch aktiv ist.
- Auf PC-Systemen hat die erste Grafikkarte den Klassencode `$00030000`, die zweite `$00038000`. Die G-REX-Firmware setzt die früh aktivierten Karten auf `$00038000`. Das lässt sich vielleicht so deuten, dass die Firmware-Entwickler das Amiga-Chipset als „erstes“ Grafiksystem sahen. GBreak setzt wieder den Wert der ersten PCI-Grafikkarte, `$00030000`.

Welche Karten die Firmware in die Klasse `$00038000` setzt, ist nicht ganz geklärt: Der Quelltext sucht Voodoo-Karten in der Klasse `$00030000`, und welche Voodoo-Varianten die Firmware behandelt, ist ebenfalls offen. Ich glaube, dass sich dieses Rätsel ohne Reverse Engineering der Firmware nicht sicher lösen lässt.

Außerdem habe ich einige Registerzugriffe der G-REX gesammelt (PCI-Bus-Reset, Interrupt, Byte-Reihenfolge). Sie haben es nie in GBreak geschafft, weil das Tool mit dem Grafiktreiber obsolet wurde. Sie stehen in der Technischen Beschreibung.

### Projektgeschichte

GBreak habe ich im Januar 2015 auf dem A4000PPC von Alexco aus dem A1K-Forum geschrieben, einer sehr netten Leihgabe, die mir die Möglichkeit gab, mich mit der G-REX zu beschäftigen. Die Copyright-Zeile im Quelltext nennt 2015, die Versionsnummer war 0.9. Getestet habe ich es mit CyberStorm PPC und G-REX 4000, mit Voodoo- und Permedia-Grafikkarten. Eine G-REX 1200 zum Testen hatte ich nie.

Am 21. Januar 2015 habe ich es im A1K-Forum veröffentlicht, im Thread „I WANT YOU FOR OPENPCI!“ (Seite 9, Beitrag #168), mit dem Quelltext als Anhang. Ich schrieb dort, dass es das laufende System patcht, dass sich damit der OpenPCI-Permedia-Treiber auf der G-REX starten lässt und dass man damit auch die langsame Shell-Ausgabe beenden kann.

Am 24. Januar 2015 berichtete ich im selben Thread (Beitrag #169), dass das nächste Problem gelöst war. Bis dahin wusste ich nicht, wie ich erkennen sollte, ob die frühe Grafikausgabe schon abgeschaltet ist. Das ist bei zwei Grafikkarten im Rechner wichtig, weil das System sonst abstürzt. Die Semaphore der Firmware brachte die Lösung. Den geplanten Ablauf habe ich beschrieben (siehe Technische Beschreibung).

Am 17. Oktober 2026, elf Jahre später, habe ich im selben Thread die Version 1.0 veröffentlicht (Beitrag #189). Das war der Versuch einer lesbareren Version von 0.9. Ich habe sie weder assembliert noch getestet, und dabei ging der Schritt verloren, der den Klassencode zurücksetzt. In einem Begleitbeitrag am selben Tag (#191) habe ich erklärt, wofür das Tool gedacht war, und einige Registerzugriffe der G-REX sowie eine unfertige Idee zum Schutz von GBreak gegen MorphOS ergänzt.

Im Dezember 2026 habe ich für dieses Archiv die Version 1.1 vorbereitet. Sie korrigiert die falschen Bezeichnungen (auch in 0.9 und 1.0), bringt den Klassencode-Schritt zurück und baut die Semaphore-Prüfung von 2015 und den MorphOS-Schutz ein. Sie ist nicht assembliert und nicht getestet, und ich kann sie nicht testen: Ich habe keine G-REX-Hardware, weil Alexcos Rechner nur eine vorübergehende Leihgabe war.

### Technische Beschreibung

Die folgende Beschreibung beruht auf dem Quelltext der Version 0.9 (68k-Assembler). GBreak bleibt nicht resident: Es läuft einmal, verändert das System und beendet sich. Es lässt sich von der Shell oder von der Workbench starten und liest keine Kommandozeilenoptionen.

1. **Bibliotheken öffnen.** GBreak öffnet die openpci.library (V2 oder höher) und die graphics.library (V39 oder höher). Lässt sich eine davon nicht öffnen, endet es mit dem Rückgabewert 5.
2. **G-REX erkennen.** Es fragt bei der openpci.library den Bustyp ab. Nur die Werte `$08` (G-REX 1200) und `$10` (G-REX 4000) führen zu weiteren Schritten; bei jedem anderen Wert beendet sich GBreak, ohne etwas zu ändern.
3. **Permedia auf der G-REX.** GBreak sucht ein PCI-Gerät der Klasse `$00038000`. Ist es eine Permedia (IDs siehe unten), setzt GBreak den Klassencode dieses Geräts in der Gerätestruktur der openpci.library wieder auf `$00030000`, den Wert der ersten PCI-Grafikkarte, und macht mit Schritt 5 weiter. Die Sprungmarke für diesen Schritt heißt im Quelltext `found_bootvga`.
4. **Andere Grafikkarten.** Sonst sucht GBreak ein Gerät der Klasse `$00030000`. Es macht nur weiter, wenn es eine 3dfx-Karte mit einer der unten genannten Geräte-IDs ist; andernfalls beendet es sich. In diesem Zweig ändert es den Klassencode nicht.
5. **graphics.library zurücksetzen.** Für jede von neun Funktionen liest GBreak aus dem Sprungvektor die Adresse der Routine, die die G-REX-Firmware eingehängt hat. Die Firmware legt die ursprüngliche Adresse der Funktion vier Bytes vor dieser Routine ab. GBreak liest sie dort aus und setzt sie mit `SetFunction` wieder ein.

**Version 1.0.** Der aufgeräumte Quelltext der Version 1.0 hat benannte Konstanten, ein Makro für das Zurücksetzen der neun Vektoren und einen Kopf, der die unterstützte Hardware auflistet: G-REX 1200 (und BlizzardVisionPPC), G-REX 4000 (und CyberVisionPPC), Permedia 2 (und CVision/BVision) und 3dfx-Voodoo-Karten. Die Namen in den Klammern meinen die Grafikkarten CyberVisionPPC und BVisionPPC, die direkt für den Erweiterungsslot des CyberStorm MK3 und des CyberStorm PPC entworfen wurden; technisch ist jede eine PCI-Bridge mit einem Slot und einer Permedia-2-Karte. Sie führt dieselben Bus-, Klassen- und ID-Prüfungen aus und setzt dieselben neun Funktionen zurück. Der Schritt, der den Klassencode wieder auf `$00030000` setzt (Schritt 3 oben), fehlt im 1.0-Listing. Das Listing ist weder assembliert noch getestet; seine `INCLUDE`-Zeile ist auskommentiert.

**Version 1.1.** Version 1.1 ist die korrigierte und vollständige Fassung. Sie bringt den Klassencode-Schritt zurück und verwendet richtige Bezeichnungen. Sie lädt `a1` vor jedem `SetFunction`-Aufruf neu, weil `a1` ein Scratch-Register ist, und schließt die Bibliotheken auf jedem Ausstiegsweg. Dazu kommen drei Dinge aus meinen Notizen:

- **Semaphore-Prüfung.** 1.1 wirkt nur, solange die Semaphore „BootVGA rendezvous“ existiert. Nach dem Zurücksetzen der neun Funktionen entfernt es die Semaphore. Ein zweiter Start findet deshalb nichts mehr rückgängig zu machen und tut nichts.
- **MorphOS-Schutz.** Gibt es ein residentes Modul „MorphOS“, tut 1.1 nichts.
- **Ablauf vom 2015-01-24.** 1.1 setzt die Schritte 1 bis 5 der folgenden Reihenfolge um. Die Schritte 6 und 7 (PCI-ROM-Kopie) sind nicht umgesetzt.

**Ablauf, wie im Forum am 2015-01-24 beschrieben.** Im zweiten Beitrag habe ich die folgende Reihenfolge beschrieben:

1. openpci.library suchen
2. Bridge identifizieren
3. Ist es eine G-REX?
4. Ist die Semaphore vorhanden?
5. Wenn ja: Semaphore entfernen und Patches deaktivieren
6. PCI-ROM ins Speicherfenster einblenden und eine Kopie ziehen
7. RAM wieder aktivieren und bei Bedarf mit der ROM-Kopie arbeiten

**Schutz gegen MorphOS.** Im Oktober 2026 habe ich den Anfang einer Routine gepostet, die GBreak gegen MorphOS härten sollte, falls der Rechner von derselben Platte bootet. Sie sucht ein residentes Modul „MorphOS“ und beendet sich, wenn sie es findet. Danach sucht sie die Semaphore „BootVGA rendezvous“ und beendet sich, wenn sie sie nicht findet. Das ist eine Nischenlösung für einen sehr speziellen Fall. Die Version 1.1 enthält beide Prüfungen.

<details>
<summary>Von GBreak geprüfte PCI-IDs und die neun zurückgesetzten Funktionen</summary>

Die Kommentare im Quelltext der Version 0.9 und die Konstantennamen der Version 1.0 enthielten einige falsche Bezeichnungen. Der Code selbst vergleicht die Werte richtig; nur die Bezeichnungen waren falsch. Die Quelltext-Dateien in diesem Archiv tragen die korrigierten Bezeichnungen (jeder korrigierte Kommentar nennt den ursprünglichen Text). Die rechte Spalte zeigt die richtige Bezeichnung.

| Wert | Bezeichnung im ursprünglichen Quelltext | Richtige Bezeichnung |
|---|---|---|
| Bustyp `$08` | G-REX 1200 | G-REX 1200 |
| Bustyp `$10` | G-REX 4000 | G-REX 4000 |
| Hersteller-ID `$104c` | Texas Instruments | Texas Instruments |
| Geräte-ID `$3d07` (mit `$104c`) | Permedia2 | TVP4020 [Permedia 2] |
| Hersteller-ID `$3d3d` | **falsch:** Texas Instruments | 3Dlabs |
| Geräte-ID `$0004` (mit `$3d3d`) | **falsch:** Permedia2 | Permedia (erste Generation) |
| Hersteller-ID `$121a` | 3dfx Interactive | 3dfx Interactive |
| Geräte-ID `$0005` | Voodoo3 | Voodoo3 |
| Geräte-ID `$0003` | **falsch:** Voodoo4 | Voodoo Banshee |
| Geräte-ID `$0009` | **unvollständig:** Voodoo5 | Voodoo4 / Voodoo5 |

Die Bezeichnung bei `$3d3d` stammt von der Chip-Beschriftung: Ich wusste damals nicht, dass Permedia-2-Chips von verschiedenen Herstellern gefertigt wurden (Stichwort „3Dlabs Alliance“). Wie der Fehler bei `$0004` entstand, ist unbekannt (Tippfehler oder Fehler in der verwendeten Quelle).

| Funktion | Offset in der graphics.library |
|---|---|
| BltBitMap | `-$1E` |
| BltTemplate | `-$24` |
| LoadView | `-$DE` |
| SetRast | `-$EA` |
| Draw | `-$F6` |
| RectFill | `-$132` |
| BltPattern | `-$138` |
| MoveSprite | `-$1AA` |
| EraseRect | `-$32A` |

</details>

<details>
<summary>Registerzugriffe der G-REX (aus meinen Notizen)</summary>

Diese Zugriffe sind nicht Teil von GBreak. Ich habe sie im Oktober 2026 als kleines Extra aus meiner Arbeit mit der G-REX gepostet. Sie gelten für die G-REX 1200 und die G-REX 4000, und die beiden Werte für den PCI-Bus-Reset werden nacheinander geschrieben.

| Adresse | Wert | Wirkung |
|---|---|---|
| `$00F60000` | `$02`, dann `$82` | PCI-Bus zurücksetzen |
| `$FFFE0010` | `$00` / `$01` | Interrupt abschalten / einschalten |
| `$FFFE0000` | `$00` / `$02` | Little-Endian-Modus / Big-Endian-Modus |

</details>

### Funktionen

- Macht die Änderungen der G-REX-Firmware an neun Funktionen der graphics.library rückgängig
- Erkennt die G-REX 1200 und die G-REX 4000
- Unterstützt Permedia- und 3dfx-Voodoo-Karten (soweit der Quelltext sie abdeckt)
- Macht die Textausgabe deutlich spürbar schneller, auch im AmigaDOS ohne Workbench (meine Beobachtung)
- Arbeitet im laufenden System, von Shell oder Workbench aus
- Keine Kommandozeilenoptionen
- Version 1.1: wirkt nur, solange die Semaphore „BootVGA rendezvous“ existiert, entfernt sie danach und tut unter MorphOS nichts

### Voraussetzungen

- Amiga 1200 oder Amiga 4000 mit G-REX
- openpci.library V2 oder höher
- graphics.library V39 oder höher (AmigaOS 3.0 oder höher)
- Eine unterstützte Grafikkarte und ihr OpenPCI-Treiber

Getestet (Version 0.9) auf einem Amiga 4000 mit CyberStorm PPC und G-REX 4000, mit Voodoo- und Permedia-Grafikkarten. Die G-REX 1200 wurde nie getestet. Ich habe Kickstart 3.1 verwendet. Die genauen Kartenmodelle lassen sich nicht mehr bestimmen. Der Permedia-Treiber, den ich verwendet habe, wurde später der OpenGFX-Treiber.

### Installation und Verwendung

GBreak von der Shell oder von der Workbench aus starten. Es braucht keine Parameter und gibt nichts aus. Ohne Startup-Sequence (NoStartup im Boot-Menü) lässt es sich sofort im AmigaDOS aufrufen. Die Quelltext-Dateien im Ordner `src/` müssen zuerst assembliert werden; sie brauchen das in den Dateiköpfen genannte Include-Set.

### Bekannte Einschränkungen

- GBreak patcht das laufende System; deshalb habe ich es „sehr unsauber“ genannt.
- Es tut nur auf einer G-REX und mit den Grafikkarten, die der Quelltext abdeckt, etwas; in allen anderen Fällen beendet es sich ohne Änderung.
- Die Versionen 1.0 und 1.1 sind nicht assembliert und nicht getestet. Version 1.1 kann ich selbst nicht testen, weil ich keine G-REX-Hardware habe (Alexcos Rechner war eine vorübergehende Leihgabe). Bei Version 1.0 ist bekannt, dass der Klassencode-Schritt fehlt.
- Der Code erkennt die G-REX 1200, das wurde aber nie getestet.
- Das ist ein nicht abgeschlossenes Experiment. Ohne Reverse Engineering der Firmware bleiben einige Fragen offen: welche Karten die Firmware in die Klasse `$00038000` setzt und welche weiteren Voodoo-Varianten sie behandelt (deshalb wurden keine weiteren Voodoo-IDs ergänzt).
- Es braucht die openpci.library. Ich hatte an eine eigenständige Version gedacht, die nur mit der Firmware arbeitet, um die Grafikausgabe auf einfacher DOS-Ebene zu beschleunigen. Eine TODO-Notiz im Quelltext der Version 0.9 nennt diese Idee („NON-OPCI-VERSION $FFFx0000“). Die Adresse deutete wohl darauf hin, dass die G-REX-Firmware etwas wie Expansion-Port-Einträge für die expansion.library baut, aber da bin ich mir nicht mehr sicher.
- Mit dem Grafiktreiber (OpenGFX) wurde das Tool obsolet.

### Versionsgeschichte

| Version | Datum | Beschreibung |
|---------|-------|--------------|
| 0.9 | 2015-01 | Versionsnummer im Quelltext; am 2015-01-21 im A1K-Forum veröffentlicht |
| 1.0 | 2026-10-17 | Aufgeräumte, lesbarere Quelltext-Fassung mit benannten Konstanten, einem Makro zum Zurücksetzen der Vektoren und einem Kopf mit der unterstützten Hardware; nicht assembliert und nicht getestet; der Klassencode-Schritt von 0.9 fehlt; im A1K-Forum veröffentlicht |
| 1.1 | 2026-12 | Korrigierte Fassung für dieses Archiv: Klassencode-Schritt wiederhergestellt, richtige Bezeichnungen, `a1` vor jedem `SetFunction` neu geladen, Semaphore-Prüfung und -Entfernung, MorphOS-Schutz, Bibliotheken auf jedem Ausstiegsweg geschlossen; nicht assembliert und nicht getestet |

---

## Gallery / Galerie

### Photos / Fotos

<!-- TODO: Fotos des Aufbaus (Amiga mit G-REX und Grafikkarte): Autor reicht sie nach. -->

### Screenshots

<!-- TODO: Screenshots der Shell-Ausgabe vor/nach GBreak oder des laufenden Treibers: Autor reicht sie nach. -->

---

## Downloads

| File / Datei | Version | Date / Datum | Notes / Hinweise |
|---|---|---|---|
| [gbreak_1.1.s](src/gbreak_1.1.s) | 1.1 | 2026-12 | Corrected version, not assembled or tested / Korrigierte Fassung, nicht assembliert und nicht getestet |
| [gbreak_1.0.s](src/gbreak_1.0.s) | 1.0 | 2026-10-17 | Code unchanged, designations corrected, known problems listed in the header / Code unverändert, Bezeichnungen korrigiert, bekannte Probleme im Kopf |
| [gbreak_0.9.s](src/gbreak_0.9.s) | 0.9 | 2015-01-21 | Code unchanged, comments corrected / Code unverändert, Kommentare korrigiert |
| Executable / Ausführbare Datei | *zu ergänzen / to be added* | *zu ergänzen / to be added* | *zu ergänzen / to be added* |

<!-- TODO: Ausführbare Datei: Autor reicht sie nach (Version und Datum eintragen). Die Dateien 0.9 und 1.0 sind UTF-8 mit den ursprünglichen deutschen Kommentaren; die Originale waren vermutlich ISO-8859-1, Einrückung kann abweichen. -->

### Source code / Quelltext

The three versions are also available as files in the folder `src/`. / Die drei Versionen liegen auch als Dateien im Ordner `src/`.

<details>
<summary>gbreak_1.1.s (1.1, 2026-12): corrected version / korrigierte Fassung, not assembled or tested / nicht assembliert und nicht getestet</summary>

```text
;==============================================================================
; GREX BREAKER V1.1
;------------------------------------------------------------------------------
; Restores the original graphics.library vectors that the GREX firmware
; replaced at power-on, so that OpenPCI drivers (Picasso96, OpenGFX) and
; AmigaDOS (NoStartup) work with the plain Amiga graphics.library again.
; (C)2015 RATTE / A1K.ORG
;
; V1.1 was written in 2026-12 for the ratte-archiv. It has NOT been
; assembled and NOT been tested. The author has no GRex hardware to test it
; with. V0.9 was tested on a GRex 4000 only, never on a GRex 1200.
;------------------------------------------------------------------------------
; Supported bridges:
;   GRex 1200 (& BlizzardVisionPPC)
;   GRex 4000 (& CyberVisionPPC)
;   The names in brackets mean the graphics cards CyberVisionPPC and BVisionPPC,
;   designed directly for the expansion slot of the CyberStorm MK3 and the
;   CyberStorm PPC: technically a PCI bridge with one slot and a Permedia 2 card.
;
; Supported graphics cards:
;   TI TVP4020 [Permedia 2] and 3Dlabs Permedia (& CVision/BVision)
;   3dfx Voodoo Banshee / Voodoo3 / Voodoo4 / Voodoo5
;
; Requires:
;   openpci.library V2+
;   graphics.library V39+
;   the include set of V0.9 (exec, graphics and openpci: _LVOpci_bus,
;   _LVOpci_find_class, opd_VendorID, opd_DeviceID, opd_ClassCode)
;------------------------------------------------------------------------------
; What it does
;   1. does nothing under MorphOS
;   2. only runs on a GRex 1200 / GRex 4000 (asked via openpci.library)
;   3. only runs while the semaphore "BootVGA rendezvous" of the GREX
;      firmware exists (forum post of 2015-01-24); no semaphore = nothing
;      to undo, so a second start does nothing
;   4. Permedia: sets the class code back to $00030000 (first graphics card)
;   5. restores nine graphics.library functions from the backup vectors that
;      the GREX firmware stores in front of its patch routines
;   6. removes the semaphore
;   Not implemented: copying the PCI ROM (steps 6 and 7 of the forum post)
;
; Changes
;   1.1  class code of the Permedia set back to $00030000 (was lost in 1.0);
;        names and comments of the PCI IDs corrected; a1 reloaded before every
;        SetFunction; semaphore check and removal; MorphOS guard; libraries
;        closed on every exit path; include set of V0.9 used again
;   1.0  cleaned-up readable version of 0.9 (2026-10, not assembled/tested)
;   0.9  first version (2015-01-21)
;==============================================================================
        INCLUDE 'DISKETTE/ALL_INCLUDES.I'

;------------------------------------------------------------------------------
; Version
;------------------------------------------------------------------------------
version macro
        dc.b    '1.1'
        endm

;------------------------------------------------------------------------------
; PCI constants
;------------------------------------------------------------------------------
PCI_BUS_GREX1200        EQU     $08
PCI_BUS_GREX4000        EQU     $10

PCI_CLASS_VGA           EQU     $00030000       ; first graphics card (VGA compatible)
PCI_CLASS_OTHERDISPLAY  EQU     $00038000       ; class given to early-activated cards by the GREX firmware

; PCI vendors
PCI_VENDOR_TI           EQU     $104C           ; Texas Instruments
PCI_VENDOR_3DLABS       EQU     $3D3D           ; 3Dlabs
PCI_VENDOR_3DFX         EQU     $121A           ; 3dfx Interactive

; PCI devices
PCI_DEVICE_TI_PERMEDIA2    EQU  $3D07           ; TVP4020 [Permedia 2]
PCI_DEVICE_3DLABS_PERMEDIA EQU  $0004           ; Permedia (first generation)
PCI_DEVICE_3DFX_BANSHEE    EQU  $0003           ; Voodoo Banshee
PCI_DEVICE_3DFX_VOODOO3    EQU  $0005           ; Voodoo3
PCI_DEVICE_3DFX_VOODOO45   EQU  $0009           ; Voodoo4 / Voodoo5 (VSA-100)

;------------------------------------------------------------------------------
; Restore one graphics.library vector
;
; The GREX firmware replaces library vectors with JMP stubs. The original
; vector is stored 4 bytes before the stub. a1 is a scratch register for
; SetFunction(), so the library base is loaded again for every call.
; Expects a6 = ExecBase. Parameter \1 = library offset (positive value).
;------------------------------------------------------------------------------
RestoreVector macro
        move.l  _gfxbase(pc),a1         ; graphics.library base
        move.l  $2-\1(a1),a0            ; address of the GREX stub (skip JMP opcode)
        move.l  -4(a0),d0               ; saved original vector
        move.l  #-\1,a0                 ; library offset (negative)
        jsr     _LVOSetFunction(a6)     ; SetFunction(library=a1, offset=a0, function=d0)
        endm

;==============================================================================
; Program entry
;==============================================================================
start:
        movem.l d0/a0,-(sp)             ; save CLI arguments
        move.l  $4.w,a6                 ; ExecBase
        clr.l   WBenchMsg               ; no Workbench message yet

; Find out how we were started
        sub.l   a1,a1                   ; a1=0 -> our own task
        jsr     -$126(a6)               ; FindTask()
        move.l  d0,a4                   ; task (process) address
        tst.l   $ac(a4)                 ; pr_CLI: 0 = started from Workbench
        beq     fromWorkbench

; Started from the CLI
        movem.l (sp)+,d0/a0             ; restore CLI arguments
        bra     run

; Started from Workbench
fromWorkbench:
        lea     $5c(a4),a0              ; pr_MsgPort
        jsr     -$180(a6)               ; WaitPort()
        lea     $5c(a4),a0
        jsr     -$174(a6)               ; GetMsg()
        move.l  d0,WBenchMsg            ; remember the startup message
        movem.l (sp)+,d0/a0             ; clean up the stack

run:
        bsr     code                    ; the program itself
        move.l  d0,-(sp)                ; save the return code
        move.l  $4.w,a6                 ; code has changed a6
        tst.l   WBenchMsg
        beq     exit                    ; started from the CLI

        jsr     -$84(a6)                ; Forbid()
        move.l  WBenchMsg(pc),a1
        jsr     -$17a(a6)               ; ReplyMsg()

exit:
        move.l  (sp)+,d0                ; return code
        rts

;------------------------------------------------------------------------------
; Data (in the code hunk)
;------------------------------------------------------------------------------
WBenchMsg:
        ds.l    1
        cnop    0,2
        even

VERString:
        dc.b    0,'$VER: '
IDString:
        dc.b    'gBreak '
        version
        dc.b    ' ('
        %getdate 3                      ; (dd-mm-yy)
        dc.b    ')',32
        dc.b    $A9,' Ratte / www.a1k.org',32   ; $A9 = (c) in ISO-8859-1
        dc.b    13,10,0
        even

_gfxname:
        dc.b    'graphics.library',0
        even
_pciname:
        dc.b    'openpci.library',0
        even
_morphosname:
        dc.b    'MorphOS',0
        even
_semname:
        dc.b    $AB,' BootVGA rendezvous ',$BB,0        ; $AB/$BB = guillemets in ISO-8859-1
        even

_gfxbase:
        dc.l    0
_pcibase:
        dc.l    0
_semaphore:
        dc.l    0

;==============================================================================
; Main program. Returns d0 = 0 (OK) or 5 (RETURN_WARN: a library is missing).
;==============================================================================
code:
        moveq   #0,d7                   ; return code
        move.l  $4.w,a6                 ; ExecBase

; MorphOS guard: do nothing if MorphOS is resident
        lea     _morphosname(pc),a1
        jsr     _LVOFindResident(a6)
        tst.l   d0
        bne     done

; Open openpci.library
        lea     _pciname(pc),a1
        moveq   #2,d0                   ; V2+
        jsr     _LVOOpenLibrary(a6)
        move.l  d0,_pcibase
        beq     error

; Open graphics.library
        lea     _gfxname(pc),a1
        moveq   #39,d0                  ; V39+
        jsr     _LVOOpenLibrary(a6)
        move.l  d0,_gfxbase
        beq     error

; Is this a GRex? openpci.library returns the bus type.
        move.l  _pcibase(pc),a6
        jsr     _LVOpci_bus(a6)
        cmp.b   #PCI_BUS_GREX1200,d0
        beq     grexFound
        cmp.b   #PCI_BUS_GREX4000,d0
        bne     cleanup

; Is the GREX early graphics output still active? The firmware leaves a
; semaphore "BootVGA rendezvous" in the system. Without it there is nothing
; to undo (not active, or GBreak has already run).
grexFound:
        move.l  $4.w,a6
        lea     _semname(pc),a1
        jsr     _LVOFindSemaphore(a6)
        move.l  d0,_semaphore
        beq     cleanup

; First graphics card, class 03.80.00 (other display controller): Permedia?
        move.l  _pcibase(pc),a6
        move.l  #0,a0                   ; start with the first device
        move.l  #PCI_CLASS_OTHERDISPLAY,d0
        jsr     _LVOpci_find_class(a6)
        tst.l   d0
        beq     findVGA
        move.l  d0,a0

        cmp.w   #PCI_VENDOR_TI,opd_VendorID(a0)
        beq     checkPermedia
        cmp.w   #PCI_VENDOR_3DLABS,opd_VendorID(a0)
        bne     findVGA

checkPermedia:
        cmp.w   #PCI_DEVICE_TI_PERMEDIA2,opd_DeviceID(a0)
        beq     permediaFound
        cmp.w   #PCI_DEVICE_3DLABS_PERMEDIA,opd_DeviceID(a0)
        bne     findVGA

; Permedia found: give it the class code of the first PCI graphics card again
permediaFound:
        move.l  #PCI_CLASS_VGA,opd_ClassCode(a0)
        bra     displayFound

; Class 03.00.00 (VGA compatible): 3dfx Voodoo? (class code is left unchanged)
findVGA:
        move.l  #0,a0
        move.l  #PCI_CLASS_VGA,d0
        jsr     _LVOpci_find_class(a6)
        tst.l   d0
        beq     cleanup
        move.l  d0,a0

        cmp.w   #PCI_VENDOR_3DFX,opd_VendorID(a0)
        bne     cleanup

        cmp.w   #PCI_DEVICE_3DFX_VOODOO3,opd_DeviceID(a0)
        beq     displayFound
        cmp.w   #PCI_DEVICE_3DFX_BANSHEE,opd_DeviceID(a0)
        beq     displayFound
        cmp.w   #PCI_DEVICE_3DFX_VOODOO45,opd_DeviceID(a0)
        bne     cleanup

; Supported graphics card found: undo the GREX patches
displayFound:
        move.l  $4.w,a6                 ; ExecBase for SetFunction()

        RestoreVector $0DE              ; LoadView()
        RestoreVector $1AA              ; MoveSprite()
        RestoreVector $01E              ; BltBitMap()
        RestoreVector $024              ; BltTemplate()
        RestoreVector $138              ; BltPattern()
        RestoreVector $132              ; RectFill()
        RestoreVector $32A              ; EraseRect()
        RestoreVector $0EA              ; SetRast()
        RestoreVector $0F6              ; Draw()

; The early graphics output is off now: remove the semaphore
        move.l  _semaphore(pc),a1
        jsr     _LVORemSemaphore(a6)
        bra     cleanup

error:
        moveq   #5,d7                   ; RETURN_WARN

; Close whatever was opened
cleanup:
        move.l  $4.w,a6
        move.l  _gfxbase(pc),d0
        beq     closePCI
        move.l  d0,a1
        jsr     _LVOCloseLibrary(a6)
closePCI:
        move.l  _pcibase(pc),d0
        beq     done
        move.l  d0,a1
        jsr     _LVOCloseLibrary(a6)

done:
        move.l  d7,d0
        rts
```

</details>

<details>
<summary>gbreak_1.0.s (1.0, 2026-10-17): code unchanged, designations corrected / Code unverändert, Bezeichnungen korrigiert</summary>

```text
;==============================================================================
; GREX BREAKER V1.0
;------------------------------------------------------------------------------
; Restores original graphics.library vectors patched by GREX firmware.
; (C)2015 RATTE / A1K.ORG
; -> 2026 cleaned-up source version (more readable than 0.9)
;------------------------------------------------------------------------------
; Archive copy (ratte-archiv, 2026-12): the code is unchanged. Only constant
; names and comments with wrong PCI designations were corrected.
; Indentation may differ from the attachment of the forum post.
; The (c) sign in the $VER string is written as $A9 (ISO-8859-1).
;
; V1.0 was NOT assembled and NOT tested. Known problems (fixed in V1.1):
;   - the step that sets the class code of the Permedia back to $00030000
;     (present in V0.9) is missing
;   - the INCLUDE line is commented out, so the LVO and opd_ symbols are
;     undefined
;   - the macro parameter syntax (\offset) may not assemble everywhere
;   - a1 is not reloaded between the SetFunction calls
;------------------------------------------------------------------------------
; Supported:
;   GRex 1200 (& BlizzardVisionPPC)
;   GRex 4000 (& CyberVisionPPC)
;   The names in brackets mean the graphics cards CyberVisionPPC and BVisionPPC,
;   designed directly for the expansion slot of the CyberStorm MK3 and the
;   CyberStorm PPC: technically a PCI bridge with one slot and a Permedia 2 card.
;
; Supported VGA (corrected; original: "3Dlabs Permedia2 (& CVision/BVision)"
;                and "3dfx Voodoo3/4/5"):
;   TI TVP4020 [Permedia 2] and 3Dlabs Permedia (& CVision/BVision)
;   3dfx Voodoo Banshee/Voodoo3/Voodoo4/Voodoo5
;
; Requires:
;   openpci.library V2+
;   graphics.library V39+
;==============================================================================
;        INCLUDE '/.I'
;------------------------------------------------------------------------------
; Version
;------------------------------------------------------------------------------
version macro
        dc.b    '1.0'
        endm

;------------------------------------------------------------------------------
; PCI constants
;------------------------------------------------------------------------------
PCI_GREX1200            EQU     $08
PCI_GREX4000            EQU     $10

PCI_CLASS_DISPLAY       EQU     $00030000
PCI_CLASS_OTHERDISPLAY  EQU     $00038000

; PCI vendors
PCI_VENDOR_TI           EQU     $104C
PCI_VENDOR_3DLABS       EQU     $3D3D   ; corrected; original name: PCI_VENDOR_TI_OLD
PCI_VENDOR_3DFX         EQU     $121A

; PCI devices
PCI_DEVICE_TI_PERMEDIA2    EQU  $3D07   ; TVP4020 [Permedia 2]; original name: PCI_DEVICE_PERMEDIA2
PCI_DEVICE_3DLABS_PERMEDIA EQU  $0004   ; Permedia, 1st generation; original name: PCI_DEVICE_PERMEDIA2_2
PCI_DEVICE_3DFX_VOODOO3    EQU  $0005   ; original name: PCI_DEVICE_VOODOO3
PCI_DEVICE_3DFX_BANSHEE    EQU  $0003   ; corrected; original name: PCI_DEVICE_VOODOO4
PCI_DEVICE_3DFX_VOODOO45   EQU  $0009   ; Voodoo4 / Voodoo5; original name: PCI_DEVICE_VOODOO5

;------------------------------------------------------------------------------
; Restore graphics.library vector
;
; GREX replaces library vectors with JMP stubs.
; The original vector is stored 4 bytes before the stub.
;------------------------------------------------------------------------------
RestoreVector macro offset
        move.l  $2-\offset(a1),a0      ; skip JMP opcode
        move.l  -4(a0),d0              ; get saved original vector
        lea     -\offset,a0             ; library offset
        jsr     _LVOSetFunction(a6)
        endm

;------------------------------------------------------------------------------
; Startup data
;------------------------------------------------------------------------------
WBenchMsg:
        ds.l    1
        cnop    0,2
        even

;------------------------------------------------------------------------------
; Version string
;------------------------------------------------------------------------------
VERString:
        dc.b    0,'$VER: '
IDString:
        dc.b    'gBreak '
        version
        dc.b    ' ('
        %getdate 3
        dc.b    ')',32
        dc.b    $A9,' Ratte / www.a1k.org',32
        dc.b    13,10,0
        even

;------------------------------------------------------------------------------
; Library names
;------------------------------------------------------------------------------
_gfxname:
        dc.b    'graphics.library',0
        even
_pciname:
        dc.b    'openpci.library',0
        even

;------------------------------------------------------------------------------
; Library bases
;------------------------------------------------------------------------------
_gfxbase:
        dc.l    0
_pcibase:
        dc.l    0
        even
		
;==============================================================================
; Program entry
;==============================================================================
start:
        move.l  $4.w,a6                 ; ExecBase sichern
        movem.l d0/a0,-(sp)             ; CLI Parameter sichern
        clr.l   WBenchMsg               ; WB Message löschen

;------------------------------------------------------------------------------
; Check startup type
;
; FindTask(NULL) liefert unseren Task.
; tc_Node.ln_Type ($ac) zeigt, ob wir von Workbench gestartet wurden.
;------------------------------------------------------------------------------
        sub.l   a1,a1                   ; a1=0 -> eigener Task
        jsr     -$126(a6)               ; FindTask()
        move.l  d0,a4                   ; TaskBase sichern
        tst.l   $ac(a4)                 ; Workbench Task?
        beq     FromWorkbench

;------------------------------------------------------------------------------
; Started from CLI
;------------------------------------------------------------------------------
FromCLI:
        movem.l (sp)+,d0/a0             ; CLI Parameter zurückholen
        bra     RunProgram

;------------------------------------------------------------------------------
; Started from Workbench
;------------------------------------------------------------------------------
FromWorkbench:
        lea     $5c(a4),a0              ; WB startup message
        jsr     -$180(a6)               ; WaitPort()
        lea     $5c(a4),a0
        jsr     -$174(a6)               ; GetMsg()
        move.l  d0,WBenchMsg            ; Message merken
        movem.l (sp)+,d0/a0             ; Stack korrigieren

;------------------------------------------------------------------------------
; Run main code
;------------------------------------------------------------------------------
RunProgram:
        bsr     code                    ; Programm ausführen
        move.l  d0,-(sp)                ; Returncode sichern

;------------------------------------------------------------------------------
; Return Workbench message if required
;------------------------------------------------------------------------------
        tst.l   WBenchMsg
        beq     ExitProgram             ; CLI gestartet

        jsr     -$84(a6)                ; Forbid()
        move.l  WBenchMsg(pc),a1
        jsr     -$17a(a6)               ; ReplyMsg()

;------------------------------------------------------------------------------
; Exit
;------------------------------------------------------------------------------
ExitProgram:
        move.l  (sp)+,d0                ; Returncode holen
        rts

;------------------------------------------------------------------------------
; Error exit
;------------------------------------------------------------------------------
Error:
        moveq   #5,d0                   ; RETURN_WARN (corrected; original comment: RETURN_FAIL)
        rts

;==============================================================================
; Main program
;==============================================================================
code:
        move.l  $4.w,a6                 ; ExecBase

;------------------------------------------------------------------------------
; Open openpci.library
;------------------------------------------------------------------------------
        lea     _pciname,a1
        moveq   #2,d0                   ; required version
        jsr     _LVOOpenLibrary(a6)
        move.l  d0,_pcibase             ; save library base
        beq     Error                   ; no OpenPCI

;------------------------------------------------------------------------------
; Open graphics.library
;------------------------------------------------------------------------------
        move.l  $4.w,a6
        lea     _gfxname,a1
        moveq   #39,d0                  ; graphics.library V39+
        jsr     _LVOOpenLibrary(a6)
        move.l  d0,_gfxbase             ; save library base
        beq     Error

;------------------------------------------------------------------------------
; Check PCI bus
;
; openpci returns the detected PCI bus type.
;
; $08 = GRex 1200
; $10 = GRex 4000
;------------------------------------------------------------------------------
        move.l  _pcibase,a6
        jsr     _LVOpci_bus(a6)

        cmp.b   #PCI_GREX1200,d0
        beq     GRexFound

        cmp.b   #PCI_GREX4000,d0
        bne     CleanupExit

;------------------------------------------------------------------------------
; Supported GRex found
;------------------------------------------------------------------------------
GRexFound:

;------------------------------------------------------------------------------
; Look for display controller.
;
; First try PCI class 03.80.00 (other display controller), the class the GREX
; firmware gives to the early-activated cards (corrected; original comment:
; "class 03.00.00 variants used by Permedia2 cards").
;------------------------------------------------------------------------------
        move.l  #0,a0
        move.l  #PCI_CLASS_OTHERDISPLAY,d0
        jsr     _LVOpci_find_class(a6)
        tst.l   d0
        beq     CheckNormalDisplay

        move.l  d0,a0

;------------------------------------------------------------------------------
; Check for Permedia (TI TVP4020 [Permedia 2] or 3Dlabs Permedia)
;------------------------------------------------------------------------------
        cmp.w   #PCI_VENDOR_TI,opd_VendorID(a0)
        beq     CheckPermediaDevice

        cmp.w   #PCI_VENDOR_3DLABS,opd_VendorID(a0)
        bne     CheckNormalDisplay

CheckPermediaDevice:
        cmp.w   #PCI_DEVICE_TI_PERMEDIA2,opd_DeviceID(a0)
        beq     DisplayFound

        cmp.w   #PCI_DEVICE_3DLABS_PERMEDIA,opd_DeviceID(a0)
        bne     CheckNormalDisplay

        bra     DisplayFound

;------------------------------------------------------------------------------
; Search normal VGA display class
;------------------------------------------------------------------------------
CheckNormalDisplay:
        move.l  #0,a0
        move.l  #PCI_CLASS_DISPLAY,d0
        jsr     _LVOpci_find_class(a6)
        tst.l   d0
        beq     CleanupExit

        move.l  d0,a0

;------------------------------------------------------------------------------
; Check for 3dfx Voodoo cards
;------------------------------------------------------------------------------
        cmp.w   #PCI_VENDOR_3DFX,opd_VendorID(a0)
        bne     CleanupExit

;------------------------------------------------------------------------------
; Supported 3dfx devices (corrected designations):
;
; $0005 = Voodoo3
; $0003 = Voodoo Banshee   (original comment: Voodoo4)
; $0009 = Voodoo4/Voodoo5  (original comment: Voodoo5)
;------------------------------------------------------------------------------
        cmp.w   #PCI_DEVICE_3DFX_VOODOO3,opd_DeviceID(a0)
        beq     DisplayFound

        cmp.w   #PCI_DEVICE_3DFX_BANSHEE,opd_DeviceID(a0)
        beq     DisplayFound

        cmp.w   #PCI_DEVICE_3DFX_VOODOO45,opd_DeviceID(a0)
        bne     CleanupExit

;------------------------------------------------------------------------------
; Supported display controller found
;------------------------------------------------------------------------------
DisplayFound:
        move.l  $4.w,a6                 ; ExecBase
        move.l  _gfxbase,a1             ; graphics.library base

;------------------------------------------------------------------------------
; Restore graphics.library functions
;
; GREX firmware replaces these vectors with own routines.
; Restore the original Amiga graphics.library entries.
;------------------------------------------------------------------------------
        RestoreVector $0DE              ; LoadView()
        RestoreVector $1AA              ; MoveSprite()
        RestoreVector $01E              ; BltBitMap()
        RestoreVector $024              ; BltTemplate()
        RestoreVector $138              ; BltPattern()
        RestoreVector $132              ; RectFill()
        RestoreVector $32A              ; EraseRect()
        RestoreVector $0EA              ; SetRast()
        RestoreVector $0F6              ; Draw()

;==============================================================================
; Cleanup
;------------------------------------------------------------------------------
CleanupExit:
        move.l  $4.w,a6                 ; ExecBase

;------------------------------------------------------------------------------
; Close graphics.library
;------------------------------------------------------------------------------
        move.l  _gfxbase,a1
        tst.l   a1
        beq     CloseOpenPCI

        moveq   #0,d0
        jsr     _LVOCloseLibrary(a6)

;------------------------------------------------------------------------------
; Close openpci.library
;------------------------------------------------------------------------------
CloseOpenPCI:
        move.l  $4.w,a6
        move.l  _pcibase,a1
        tst.l   a1
        beq     ProgramDone

        moveq   #0,d0
        jsr     _LVOCloseLibrary(a6)

;------------------------------------------------------------------------------
; Return OK
;------------------------------------------------------------------------------
ProgramDone:
        moveq   #0,d0
        rts
```

</details>

<details>
<summary>gbreak_0.9.s (0.9, 2015-01-21): code unchanged, comments corrected / Code unverändert, Kommentare korrigiert</summary>

```text
; GREX BREAKER V0.9 (C)2015 RATTE / A1K.ORG
; -----------------------------------------
; Archive copy (ratte-archiv, 2026-12): the code is unchanged. Only wrong
; comments were corrected; each corrected comment names the original text.
; Indentation may differ from the attachment of the forum post.
; The (c) sign in the $VER string is written as $A9 (ISO-8859-1).
; -----------------------------------------
    INCLUDE    'DISKETTE/ALL_INCLUDES.I'
; - = TODO - NON-OPCI-VERSION $FFFx0000 = -

version    macro
    dc.b    '0.9'
    endm
; ------------------------------------------------------------------------------
start:
        move.l  $4.w,a6                 ; ExecBase sichern
        movem.l d0/a0,-(sp)             ; Rette Kommandozeile
        clr.l   WBenchMsg               ; sicherheitshalber

; Teste, von wo gestartet wurde
; -----------------------------
        sub.l   a1,a1                   ; a1=0 = eigener Task
        jsr     -$126(a6)               ; wo sind wir?
        move.l  d0,a4                   ; Adresse retten

        tst.l   $ac(a4)                 ; Laufen wir unter WB?
        beq.s   fromWorkbench           ; wenn so

; Wir wurden vom CLI gestartet
; ----------------------------
        movem.l (sp)+,d0/a0             ; Parms Kommandozeile holen
        bra     run                     ; und starten

; Wir wurden von Workbench gestartet
; ----------------------------------
fromWorkbench:
        lea     $5c(a4),a0              ; Warten auf
        jsr     -$180(a6)               ; Start-Message
        lea     $5c(a4),a0              ; Message ist da
        jsr     -$174(a6)               ; abholen und
        move.l  d0,WBenchMsg            ; sichen

        movem.l (sp)+,d0/a0             ; bringe Stack i.O.

run:
        bsr     code                    ; rufe unser Programm auf
        move.l  d0,-(sp)                ; rette seinen Return-Code
        tst.l   WBenchMsg               ; gibt´s eine WB-Message
        beq     exit                    ; nein: dann war´s CLI

        jsr     -$84(a6)                ; keine Unterbrechung jetzt
        move.l  WBenchMsg(pc),a1        ; hole die Message
        jsr     -$17a(a6)               ; und gib sie zurück

exit:
        move.l  (sp)+,d0                ; hole Return-Code
        rts                             ; das war´s

WBenchMsg:
        ds.l    1
        cnop    0,2
    even
; ------------------------------------------------------------------------------
VERString:
    dc.b    0,'$VER: '
IDString:
    dc.b    'gBreak '
    version                        ; version
    dc.b    ' ('
    %getdate    3                ; (dd-mm-yy)
    dc.b    ')',32
    dc.b    $A9,' Ratte / www.a1k.org',32
    dc.b    13,10,0
    even
_gfxname:
        dc.b    `graphics.library`,0
        even
_pciname:
        dc.b    `openpci.library`,0
        even
_gfxbase:
    dc.l    0
_pcibase:
    dc.l    0
; ------------------------------------------------------------------------------
error:
        moveq   #5,d0                   ; Return-Code 5 = RETURN_WARN (corrected; original comment: ERROR)
        rts                             ; und unseren Code verlassen

; ##############################################################################
code:
        move.l  $4.w,a6                 ; ExecBase sichern
        lea     _pciname,a1             ; openpci.library
    moveq    #2,d0            ; V2+
        jsr     _LVOOpenLibrary(a6)     ; öffnen
        move.l  d0,_pcibase             ; und den Zeiger in _pcibase sichern
        beq     error                   ; bei Misserfolg raus hier

        move.l  $4.w,a6                 ; ExecBase sichern
        lea     _gfxname,a1             ; graphics.library
    moveq    #39,d0            ; V39+
        jsr     _LVOOpenLibrary(a6)     ; öffnen
        move.l  d0,_gfxbase             ; und den Zeiger in _gfxbase sichern
        beq     error                   ; bei Misserfolg raus hier

    move.l    _pcibase,a6
    jsr    _LVOpci_bus(a6)

    cmp.b    #$08,d0            ; GRex 1200
    beq    found_grex

    cmp.b    #$10,d0            ; GRex 4000
    bne    quit

found_grex:
    move.l    #0,a0
    move.l    #$00038000,d0
    jsr    _LVOpci_find_class(a6)
    tst.l    d0
    beq    no_other_display

    move.l    d0,a0

    cmp.w    #$104c,opd_VendorID(a0)    ; $104c = Texas Instruments Inc.
    beq    found_ti

    cmp.w    #$3d3d,opd_VendorID(a0)    ; $3d3d = 3Dlabs (corrected; original comment: Texas Instruments Inc.)
    bne    no_other_display

found_ti:
    cmp.w    #$3d07,opd_DeviceID(a0)    ; $3D07 = TI TVP4020 [Permedia 2] (original comment: Permedia2)
    beq    found_p2

    cmp.w    #$0004,opd_DeviceID(a0)    ; $0004 = 3Dlabs Permedia, 1st generation (corrected; original comment: Permedia2)
    bne    no_other_display

found_p2:
    move.l    #$00030000,opd_ClassCode(a0)
    bra    found_bootvga

no_other_display:
    move.l    #0,a0
    move.l    #$00030000,d0
    jsr    _LVOpci_find_class(a6)
    tst.l    d0
    beq    quit

    move.l    d0,a0

    cmp.w    #$121a,opd_VendorID(a0)    ; $121a = 3dfx Interactive Inc.
    bne    quit

    cmp.w    #$0005,opd_DeviceID(a0)    ; $0005 = Voodoo3
    beq    found_bootvga

    cmp.w    #$0003,opd_DeviceID(a0)    ; $0003 = Voodoo Banshee (corrected; original comment: Voodoo4)
    beq    found_bootvga

    cmp.w    #$0009,opd_DeviceID(a0)    ; $0009 = Voodoo4 / Voodoo5 (corrected; original comment: Voodoo5)
    bne    quit

found_bootvga:
;        move.l  _libbase,a1             ; Zeiger der graphics.library nach A1 laden
;        move.l  _codebase,d0            ; Zeiger auf unseren reservierten Speicher nach D0 laden
;        lea     -$de,a0                 ; Offset für LOADVIEW in A0 ablegen
;        jsr     -$1a4(a6)               ; Unsere Routine anstelle von LOADVIEW in die GFXLIB einbinden

    move.l    $4.w,a6
    move.l    _gfxbase,a1

    move.l    $2-$0de(a1),a0        ; LoadView (+ skip jmp-instr.)
    move.l    -$4(a0),d0        ; grex-fw backup of org. offset
    lea    -$0de,a0        ; Offset für LoadView
    jsr    _LVOSetFunction(a6)    ; org. Offset reaktivieren

    move.l    $2-$1aa(a1),a0        ; MoveSprite (+ skip jmp-instr.)
    move.l    -$4(a0),d0        ; grex-fw backup of org. offset
    lea    -$1aa,a0        ; Offset für MoveSprite
    jsr    _LVOSetFunction(a6)    ; org. Offset reaktivieren

    move.l    $2-$01e(a1),a0        ; BltBitMap (+ skip jmp-instr.)
    move.l    -$4(a0),d0        ; grex-fw backup of org. offset
    lea    -$01e,a0        ; Offset für BltBitMap
    jsr    _LVOSetFunction(a6)    ; org. Offset reaktivieren

    move.l    $2-$024(a1),a0        ; BltTemplate (+ skip jmp-instr.)
    move.l    -$4(a0),d0        ; grex-fw backup of org. offset
    lea    -$024,a0        ; Offset für BltTemplate
    jsr    _LVOSetFunction(a6)    ; org. Offset reaktivieren

    move.l    $2-$138(a1),a0        ; BltPattern (+ skip jmp-instr.)
    move.l    -$4(a0),d0        ; grex-fw backup of org. offset
    lea    -$138,a0        ; Offset für BltPattern
    jsr    _LVOSetFunction(a6)    ; org. Offset reaktivieren

    move.l    $2-$132(a1),a0        ; RectFill (+ skip jmp-instr.)
    move.l    -$4(a0),d0        ; grex-fw backup of org. offset
    lea    -$132,a0        ; Offset für RectFill
    jsr    _LVOSetFunction(a6)    ; org. Offset reaktivieren

    move.l    $2-$32a(a1),a0        ; EraseRect (+ skip jmp-instr.)
    move.l    -$4(a0),d0        ; grex-fw backup of org. offset
    lea    -$32a,a0        ; Offset für EraseRect
    jsr    _LVOSetFunction(a6)    ; org. Offset reaktivieren

    move.l    $2-$0ea(a1),a0        ; SetRast (+ skip jmp-instr.)
    move.l    -$4(a0),d0        ; grex-fw backup of org. offset
    lea    -$0ea,a0        ; Offset für SetRast
    jsr    _LVOSetFunction(a6)    ; org. Offset reaktivieren

    move.l    $2-$0f6(a1),a0        ; Draw (+ skip jmp-instr.)
    move.l    -$4(a0),d0        ; grex-fw backup of org. offset
    lea    -$0f6,a0        ; Offset für Draw
    jsr    _LVOSetFunction(a6)    ; org. Offset reaktivieren

quit:
    move.l    $4.w,a6
    moveq    #0,d0
    move.l    _gfxbase,a1
    jsr    _LVOCloseLibrary(a6)

    move.l    $4.w,a6
    moveq    #0,d0
    move.l    _pcibase,a1
    jsr    _LVOCloseLibrary(a6)
    
    moveq    #0,d0
    rts
```

</details>

---

## References / Quellen

- A1K forum, thread "I WANT YOU FOR OPENPCI!", page 9, post #168, 2015-01-21: 

<https://www.a1k.org/forum/index.php?threads/18257/post-806452>

- A1K forum, same thread, post #169, 2015-01-24: 

<https://www.a1k.org/forum/index.php?threads/18257/post-807419>

- A1K forum, same thread, post #189, version 1.0, 2026-10-17: 

<https://www.a1k.org/forum/index.php?threads/18257/post-1955808>

- A1K forum, same thread, post #191, accompanying post with G-REX notes, 2026-10-17: 

<https://www.a1k.org/forum/index.php?threads/18257/post-1955823>

---

<sub>Project page last updated / Seite zuletzt aktualisiert: 2026-12-06</sub>
