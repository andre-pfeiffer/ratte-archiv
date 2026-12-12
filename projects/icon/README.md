# icon.library 45.5 / AmigaOS 3.9 icon.library without the 020+ restriction

> **EN:** icon.library 45.5 is a modified version of the icon.library of AmigaOS 3.9 that no longer needs a 68020 or better CPU and uses presettings that display the icons of Workbench 3.1, 2.x and 1.x without problems. It was made so that a real, as compatible as possible Kickstart 3.9 ROM could be built. The Aminet archive `Icon455p.lha` contains it as a patch for version 45.4.
>
> **DE:** icon.library 45.5 ist eine veränderte Fassung der icon.library von AmigaOS 3.9, die keine 68020-CPU oder besser mehr voraussetzt und Voreinstellungen verwendet, mit denen die Icons von Workbench 3.1, 2.x und 1.x problemlos angezeigt werden. Sie entstand, damit sich ein echtes, möglichst kompatibles Kickstart-3.9-ROM bauen lässt. Das Aminet-Archiv `Icon455p.lha` enthält sie als Patch für die Version 45.4.

## Release Information / Eckdaten

| | |
|---|---|
| **Project start / Projektbeginn** | 2006-04 |
| **First release / Erste Veröffentlichung** | 2009-11-18 (Aminet, patch archive `Icon455p.lha`); earlier versions were internal development versions, never published / frühere Fassungen waren interne Entwicklungsversionen, nie veröffentlicht |
| **Latest version / Aktuelle Version** | 45.5 (2009-11) |
| **Platform / Plattform** | Amiga, AmigaOS 3.9 (BoingBag 2 or later / BoingBag 2 oder neuer), Kickstart 3.9 |
| **Type / Art** | Software (library patch / Bibliotheks-Patch) |
| **Status** | Completed / Abgeschlossen |
| **Distribution / Verbreitung** | Aminet (util/wb) |
| **License / Lizenz** | Archive freely redistributable; the patched library is subject to the same restrictions as the original V45.1 and the patched V45.4 / Archiv frei weiterverteilbar; die gepatchte Bibliothek unterliegt denselben Einschränkungen wie das Original V45.1 und die gepatchte V45.4 |
| **Authors / Autoren** | Doobrey & Ratte (as named on Aminet / laut Aminet) |
| **Based on / Basiert auf** | icon.library V45.1 of AmigaOS 3.9 BoingBag 2 and the unofficial V45.4 by Mikolaj Calusinski / icon.library V45.1 aus AmigaOS 3.9 BoingBag 2 und der inoffiziellen V45.4 von Mikolaj Calusinski |
| **Related projects / Verwandte Projekte** | [Kickstart 3.9](../kickstart3x/) · [Holzbrett](../holzbrett/) |

---

## English

### Overview

icon.library 45.5 is a modified icon.library for AmigaOS 3.9. The versions before it, 45.1 from AmigaOS 3.9 BoingBag 2 and the unofficial update 45.4, work only on CPUs from the 68020 up. Version 45.5 removes this restriction and changes the presettings of the library so that the icons of Workbench 3.1, and also of 1.x and 2.x, are displayed without problems when no preferences have been loaded. It remains fully compatible with AmigaOS 3.9.

The Aminet archive does not contain the library itself, but a patch file. It is applied to the 45.4 library, which you have to have already.

### Why it was made

I made version 45.5 first of all so that a real and as compatible as possible Kickstart 3.9 ROM could be built. The question behind it was: what does a 3.9 ROM need, if it should be a worthy successor of Kickstart 3.1? In my understanding, a 3.9 ROM has to have all the functions of its predecessor. Existing components are kept or, where available, replaced by current versions. This applies to the icon.library as well: in the new ROM it should replace its predecessor, and not simply be missing or leave the old version in place. The 020+ restriction of the original and its need to modify itself made that impossible on the small machines, and in a ROM.

Whether you use it or not is for everyone to decide for themselves. It is a by-product of the Kickstart 3.9 work (see [Kickstart 3.9](../kickstart3x/)) and not a stand-alone product.

### Background

Amiga Inc. never produced a Kickstart 3.9. Instead, all additions of AmigaOS 3.9 are loaded into memory at boot time by SetPatch. As there was no 3.9 ROM from the manufacturer, the idea was to build one ourselves.

Two problems had to be solved for such a ROM:

1. **Space.** A Kickstart ROM has 512 KB. The problem was solved by replacing the `workbench.library` with `wbfind40.1`. According to my forum post of 2007, this approach has been proven since the Kickstart 3.1 of the A4000T and works on all other systems as well.
2. **The 020+ restriction.** In my view, it seems to have been built in only to set the better systems apart. Amiga Inc. apparently did not want small 68k machines with AmigaOS 3.9, which disappointed especially the retro fans. The restriction consists of a CPU check and two 68020+ instructions in the icon.library.

### Project History

To run an A500, A1000 or A2000 with Kickstart 3.9, the library had to be changed only a little. In addition, the icon.library is, in a wider sense, self-modifying: it writes data into itself. This is impossible in a ROM. To my surprise, it is not even necessary, and in my view the original programmer did not do a very good job here. The result of this adaptation and of the adaptation to 68k CPUs is version 45.5.

The version string of the library, `icon.library 45.5 (23.4.2006)`, gives 23 April 2006 as its build date. The A1K forum shows that version 45.5 was in use in October 2007: on 2007-10-23 I answered in the thread "AmigaOS 3.5 & 3.9 - ALLE Updates" a user who had reported problems with it (see Known Limitations). The patch archive `Icon455p.lha` was uploaded to Aminet on 2009-11-18, with Doobrey and me named as authors. Before that, the library was an internal development version, never published.

Doobrey is the developer of the tools Remus and RomSplit, without which there would be no custom ROMs. He also helped with adapting many libraries to make them usable in a ROM.

### Technical Description

icon.library 45.5 is distributed as a patch. The archive contains two files: the patch file `icon.pch` and a readme. You create the 45.5 library from the 45.4 library of Mikolaj Calusinski with the command `spatch` (Copyright © 1992 SAS Institute, Inc.), which is part of the SAS/C distribution. `spatch` updates an old version of a program to a better one: all it needs is the `spatch` executable and a patch file (`.pch`) created by the developer of the updated software. `spatch` itself is not part of the archive.

The changes against 45.1 and 45.4, as I described them in the forum:

- **No 020+ restriction.** The CPU check and the two 68020+ instructions have been changed, so the library runs on 68000 machines as well.
- **No self-modification.** The library no longer needs to write data into itself, which makes it usable from a ROM.
- **Different presettings.** The basic settings are chosen for the highest possible compatibility. Classic Icons with IconBorder are stored as the presetting, so that the display matches the icon.library of the Kickstart 3.1 ROM. Without loaded preferences, the icons of Workbench 3.1 and of 1.x and 2.x are displayed without problems. NewIcons are disabled by default and have to be enabled with IPrefs and Settings. With Workbench 3.9, the preferences are normally present, and Workbench shows NewIcons without problems.

### Features

- Works without a 68020 or better CPU
- Presetting Classic Icons with IconBorder: the display matches the icon.library of the Kickstart 3.1 ROM, and icons of Workbench 3.1, 2.x and 1.x are displayed without problems
- Fully compatible with AmigaOS 3.9
- Usable in a Kickstart 3.9 ROM
- Distributed as a small patch (the archive contains no library code)

### Requirements

- AmigaOS 3.9 BoingBag 2 or later (as stated in the Aminet short description)
- The unofficial icon.library 45.4 by Mikolaj Calusinski in `LIBS:`
- The patch tool `spatch` (part of the SAS/C distribution, not included in the archive)

A 68000 CPU is enough. Tested on my Amiga 1000 Holzbrett, on an Amiga 1000 with Rejuvenator and in WinUAE with the Amiga 500 setting.

### Installation and Usage

First rename the 45.4 library to `icon.library.old`. Then create the 45.5 library with the patch file from the archive:

```
spatch -picon.pch -oLIBS:icon.library LIBS:icon.library.old
```

If you want to see NewIcons, you have to enable them with IPrefs and Settings, because they are disabled by default in 45.5.

### Known Limitations

- The patch needs the 45.4 library as its input. The archive does not contain a library.
- NewIcons are disabled by default. In October 2007, a user reported that with 45.5 Glow icons and NewIcons were shown only as small squares. My explanation at that time: NewIcons had not been enabled with IPrefs and Settings, and the user's icons probably contained only NewIcons data and no longer the additional old icon data, which would have been displayed instead.
- The patch is completely unofficial (see Notes).

### Version History

| Version | Date | Notes |
|---------|------|-------|
| 45.1 | *zu ergänzen / to be added* | Shipped with AmigaOS 3.9 BoingBag 2; 020+ only; cannot be used in a ROM |
| 45.4 | *zu ergänzen / to be added* | Unofficial update by Mikolaj Calusinski; 020+ only; cannot be used in a ROM |
| 45.5 | 2006-04-23 | Build date according to the version string `icon.library 45.5 (23.4.2006)`; made for the Kickstart 3.9 ROM; internal development version, never published |
| 45.5 | 2007-10-23 | In use and discussed in the A1K forum (earliest known mention) |
| 45.5 (patch `Icon455p`) | 2009-11-18 | Uploaded to Aminet as a patch for 45.4: no 020+ restriction, OS3.1-compatible presettings |

---

## Deutsch

### Übersicht

icon.library 45.5 ist eine veränderte icon.library für AmigaOS 3.9. Die Versionen davor, 45.1 aus AmigaOS 3.9 BoingBag 2 und das inoffizielle Update 45.4, laufen nur auf CPUs ab dem 68020. Version 45.5 hebt diese Einschränkung auf und ändert die Voreinstellungen der Bibliothek so, dass die Icons von Workbench 3.1, aber auch von 1.x und 2.x, problemlos angezeigt werden, wenn keine Preferences geladen wurden. Sie bleibt voll kompatibel zu AmigaOS 3.9.

Das Aminet-Archiv enthält nicht die Bibliothek selbst, sondern eine Patch-Datei. Sie wird auf die 45.4-Bibliothek angewendet, die man schon besitzen muss.

### Warum es entstand

Ich habe die Version 45.5 in erster Linie gemacht, damit sich ein echtes und möglichst kompatibles Kickstart-3.9-ROM bauen lässt. Die Frage dahinter war: Was braucht ein 3.9-ROM, wenn es ein würdiger Nachfolger von Kickstart 3.1 sein soll? Nach meinem Verständnis muss ein 3.9-ROM alle Funktionen seines Vorgängers haben. Vorhandene Bestandteile bleiben erhalten oder werden, wo verfügbar, durch aktuelle Versionen ersetzt. Das gilt auch für die icon.library: Im neuen ROM soll sie ihren Vorgänger ersetzen und nicht einfach fehlen oder die alte Version darin bleiben lassen. Die 020+-Beschränkung des Originals und die Selbstmodifikation machten das auf den kleinen Rechnern und in einem ROM unmöglich.

Ob man sie verwendet oder nicht, muss jeder selbst entscheiden. Sie ist ein Nebenprodukt der Arbeit am Kickstart 3.9 (siehe [Kickstart 3.9](../kickstart3x/)) und kein eigenständiges Produkt.

### Hintergrund

Amiga Inc. hat nie ein Kickstart 3.9 produziert. Stattdessen werden alle Ergänzungen von AmigaOS 3.9 beim Start von SetPatch in den Speicher eingebunden. Da der Hersteller kein 3.9-ROM machte, war die Idee, selbst eines zu bauen.

Für ein solches ROM waren zwei Probleme zu lösen:

1. **Platz.** Ein Kickstart-ROM hat 512 KB. Das Problem wurde gelöst, indem die `workbench.library` gegen `wbfind40.1` ausgetauscht wurde. Nach meinem Forenbeitrag von 2007 ist dieser Ansatz seit dem Kickstart 3.1 des A4000T bewährt und funktioniert auf allen anderen Systemen ebenso.
2. **Die 020+-Beschränkung.** Aus meiner Sicht scheint sie nur eingebaut worden zu sein, um die besseren Systeme abzugrenzen. Amiga Inc. wollte offenbar keine kleinen 68k-Rechner mit AmigaOS 3.9, was vor allem die Retro-Anhänger enttäuscht hat. Die Beschränkung besteht aus einer CPU-Abfrage und zwei 68020+-Instruktionen in der icon.library.

### Projektgeschichte

Um einen A500, A1000 oder A2000 mit Kickstart 3.9 zu betreiben, musste die Bibliothek nur minimal verändert werden. Außerdem ist die icon.library im weiteren Sinne selbstmodifizierend: Sie schreibt Daten in sich selbst. Das ist in einem ROM nicht möglich. Zu meiner Überraschung ist es auch gar nicht nötig, und der ursprüngliche Programmierer hat hier aus meiner Sicht nicht sehr gut gearbeitet. Das Ergebnis dieser Anpassung und der Anpassung an 68k-CPUs ist die Version 45.5.

Der Versionsstring der Bibliothek, `icon.library 45.5 (23.4.2006)`, nennt den 23. April 2006 als Build-Datum. Das A1K-Forum zeigt, dass die Version 45.5 im Oktober 2007 im Einsatz war: Am 23. Oktober 2007 habe ich im Thread „AmigaOS 3.5 & 3.9 - ALLE Updates“ einem Nutzer geantwortet, der Probleme damit gemeldet hatte (siehe Bekannte Einschränkungen). Das Patch-Archiv `Icon455p.lha` wurde am 18. November 2009 auf Aminet hochgeladen, mit Doobrey und mir als Autoren. Davor war die Bibliothek eine interne Entwicklungsversion, nie veröffentlicht.

Doobrey ist der Entwickler der Werkzeuge Remus und RomSplit, ohne die es keine Custom-ROMs gäbe. Außerdem hat er bei der Anpassung vieler Bibliotheken geholfen, um sie ROM-tauglich zu machen.

### Technische Beschreibung

icon.library 45.5 wird als Patch verteilt. Das Archiv enthält zwei Dateien: die Patch-Datei `icon.pch` und eine Readme. Die 45.5-Bibliothek entsteht aus der 45.4-Bibliothek von Mikolaj Calusinski mit dem Befehl `spatch` (Copyright © 1992 SAS Institute, Inc.), der Teil der SAS/C-Distribution ist. `spatch` aktualisiert eine alte Version eines Programms auf eine bessere: Man braucht nur das Programm `spatch` und eine Patch-Datei (`.pch`), die der Entwickler der aktualisierten Software erstellt hat. `spatch` selbst gehört nicht zum Archiv.

Die Änderungen gegenüber 45.1 und 45.4, wie ich sie im Forum beschrieben habe:

- **Keine 020+-Beschränkung.** Die CPU-Abfrage und die zwei 68020+-Instruktionen wurden verändert, die Bibliothek läuft also auch auf 68000-Rechnern.
- **Keine Selbstmodifikation.** Die Bibliothek muss keine Daten mehr in sich selbst schreiben, dadurch ist sie aus einem ROM heraus nutzbar.
- **Andere Voreinstellungen.** Die Grundeinstellungen sind auf größtmögliche Kompatibilität gewählt. Als Voreinstellung sind „Classic Icons“ mit IconBorder hinterlegt, sodass die Darstellung der icon.library aus dem Kickstart-3.1-ROM entspricht. Ohne geladene Preferences werden die Icons von Workbench 3.1 sowie 1.x und 2.x problemlos angezeigt. NewIcons sind standardmäßig deaktiviert und müssen mit IPrefs und Settings aktiviert werden. Bei Workbench 3.9 sind die Preferences normalerweise vorhanden, und die Workbench zeigt NewIcons problemlos an.

### Funktionen

- Läuft ohne 68020-CPU oder besser
- Voreinstellung „Classic Icons“ mit IconBorder: Die Darstellung entspricht der icon.library aus dem Kickstart-3.1-ROM, und Icons von Workbench 3.1, 2.x und 1.x werden problemlos angezeigt
- Voll kompatibel zu AmigaOS 3.9
- In einem Kickstart-3.9-ROM nutzbar
- Wird als kleiner Patch verteilt (das Archiv enthält keinen Bibliothekscode)

### Voraussetzungen

- AmigaOS 3.9 BoingBag 2 oder neuer (laut Kurzbeschreibung auf Aminet)
- Die inoffizielle icon.library 45.4 von Mikolaj Calusinski in `LIBS:`
- Das Patch-Werkzeug `spatch` (Teil der SAS/C-Distribution, nicht im Archiv enthalten)

Eine 68000-CPU genügt. Getestet auf meinem Amiga 1000 Holzbrett, auf einem Amiga 1000 mit Rejuvenator und in WinUAE mit der Einstellung Amiga 500.

### Installation und Verwendung

Zuerst die 45.4-Bibliothek in `icon.library.old` umbenennen. Dann die 45.5-Bibliothek mit der Patch-Datei aus dem Archiv erzeugen:

```
spatch -picon.pch -oLIBS:icon.library LIBS:icon.library.old
```

Wenn man NewIcons sehen möchte, muss man sie mit IPrefs und Settings aktivieren, denn sie sind in 45.5 standardmäßig deaktiviert.

### Bekannte Einschränkungen

- Der Patch braucht die 45.4-Bibliothek als Ausgangsdatei. Das Archiv enthält keine Bibliothek.
- NewIcons sind standardmäßig deaktiviert. Im Oktober 2007 meldete ein Nutzer, dass mit 45.5 Glow-Icons und NewIcons nur als kleine Quadrate angezeigt wurden. Meine damalige Erklärung: NewIcons waren mit IPrefs und Settings nicht aktiviert, und die Icons des Nutzers enthielten vermutlich nur noch NewIcon-Daten und nicht mehr die zusätzlichen alten Icondaten, die dann angezeigt worden wären.
- Der Patch ist völlig inoffiziell (siehe Hinweise).

### Versionsgeschichte

| Version | Datum | Beschreibung |
|---------|-------|--------------|
| 45.1 | *zu ergänzen / to be added* | Mit AmigaOS 3.9 BoingBag 2 ausgeliefert; nur 020+; nicht in einem ROM nutzbar |
| 45.4 | *zu ergänzen / to be added* | Inoffizielles Update von Mikolaj Calusinski; nur 020+; nicht in einem ROM nutzbar |
| 45.5 | 2006-04-23 | Build-Datum laut Versionsstring `icon.library 45.5 (23.4.2006)`; für das Kickstart-3.9-ROM gemacht; interne Entwicklungsversion, nie veröffentlicht |
| 45.5 | 2007-10-23 | Im A1K-Forum im Einsatz und diskutiert (früheste bekannte Erwähnung) |
| 45.5 (Patch `Icon455p`) | 2009-11-18 | Auf Aminet als Patch für 45.4 hochgeladen: keine 020+-Beschränkung, OS3.1-kompatible Voreinstellungen |

---

## Gallery / Galerie

<!-- TODO: Screenshots gewünscht, zum Beispiel Workbench mit Icons unter 45.5 auf einem 68000-Rechner (A500/A1000/A2000), Vergleich mit 45.4, NewIcons aktiviert und deaktiviert. Auf Aminet ist kein Screenshot hinterlegt. -->

*zu ergänzen / to be added*

---

## Downloads

| File / Datei | Version | Date / Datum | Source / Quelle |
|---|---|---|---|
| [Icon455p.lha](https://aminet.net/util/wb/Icon455p.lha) | 45.5 | 2009-11-18 | Aminet (util/wb); contains `icon.pch` and `icon.readme` / enthält `icon.pch` und `icon.readme` |

---

## References / Quellen

- Aminet, Icon455p.lha (Patch for 45.5 icon.library, 2009-11-18): <https://aminet.net/package/util/wb/Icon455p>
- A1K forum, thread "AmigaOS 3.5 & 3.9 - ALLE Updates (old)", page 8, post #159, 2007-10-23: <https://www.a1k.org/forum/index.php?threads/6539/post-96849>
- DoobreyNet, "beta stuff" page of Doobrey (link provided by the author as the place for Remus and RomSplit): <http://www.doobreynet.co.uk/beta/>

The texts of both pages were provided by the author; the links themselves were not opened and checked. / Die Texte beider Seiten hat der Autor eingefügt; die Links selbst wurden nicht geöffnet und geprüft.

---

## Notes / Hinweise

**EN:** The patch is completely unofficial. It has not been approved by Amiga Inc. or by Haage & Partner, and using it is at your own risk. Only the archive may be freely redistributed. The library created with it contains code from the AmigaOS 3.9 icon.library and from Mikolaj Calusinski's 45.4 patch and is therefore subject to the same restrictions as the original V45.1 or the patched V45.4.

**DE:** Der Patch ist völlig inoffiziell. Er wurde weder von Amiga Inc. noch von Haage & Partner genehmigt, und die Verwendung geschieht auf eigene Gefahr. Frei weiterverteilt werden darf nur das Archiv. Die damit erzeugte Bibliothek enthält Code aus der icon.library von AmigaOS 3.9 und aus dem 45.4-Patch von Mikolaj Calusinski und unterliegt daher denselben Einschränkungen wie das Original V45.1 beziehungsweise die gepatchte V45.4.

---

<sub>Project page last updated / Seite zuletzt aktualisiert: 2026-12-13</sub>
