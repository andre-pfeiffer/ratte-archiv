# P96 VESA Modes / Ready-made VESA screen modes for Picasso96

> **EN:** P96 VESA Modes is an importable Picasso96 mode list for Amiga RTG graphics cards. It contains VESA timings for 60 Hz from 320×240 to 2048×1536 in all four colour depths, plus four additional 75 Hz modes for PC-Task and UAE.
>
> **DE:** P96 VESA Modes ist eine importierbare Picasso96-Modeliste für Amiga-RTG-Grafikkarten. Sie enthält VESA-Timings für 60 Hz von 320×240 bis 2048×1536 in allen vier Farbtiefen sowie vier zusätzliche 75-Hz-Modi für PC-Task und UAE.

## Release Information / Eckdaten

| | |
|---|---|
| **Project start / Projektbeginn** | 2012-01 |
| **First release / Erste Veröffentlichung** | 2012-01-20 |
| **Latest version / Aktuelle Version** | Single version / Einzige Fassung |
| **Platform / Plattform** | Amiga RTG, Picasso96 |
| **Type / Art** | Software (Picasso96 mode settings / Picasso96-Modeeinstellungen) |
| **Status** | Completed / Abgeschlossen |
| **Distribution / Verbreitung** | a1k.org forum |
| **License / Lizenz** | Freely usable / Frei verwendbar |
| **Related projects / Verwandte Projekte** | [HighGFX](../highgfx/) · [HD720](../hd720/) · [Xtreme](../xtreme/) · [SuperPlus](../superplus/) · [Radeon](../radeon/) |

---

## English

### Overview

P96 VESA Modes is a ready-made list of screen modes for Picasso96. It contains the VESA standard timings for 60 Hz from 320×240 up to 2048×1536, each in four colour depths (8, 16, 24 and 32 bit). At the end of the list there are four additional modes with 75 Hz (320×200, 640×200, 640×400 and 640×512), which are meant for PC-Task and UAE.

The list is imported once with Picasso96Mode. Modes that a particular graphics card does not support can then simply be deleted. The resolutions are suitable for TFT monitors.

### Why it was made

Picasso96 did not generate VESA modes for all four colour depths by default. The question was how to get a complete, usable set of modes without entering every mode and every colour depth by hand. My answer was to deliver the complete list and to let the user remove what does not work. That is faster than building the list up mode by mode.

The list was meant to cover as many devices as possible, so it also contains modes beyond the specifications of some monitors. I could not test all modes on hardware. That they work is based on knowledge of the VESA standard, not on tests.

Unlike HighGFX and HD720, which add display modes to the native ECS/AGA chipset, P96 VESA Modes is only for RTG graphics cards and Picasso96.

### Background

Depending on the graphics card or chip, some colour depths and some refresh rates are not supported. With Picasso96 it is tedious to set up every resolution for each of the four colour depths by hand, and a missing mode is only noticed in use. A prepared list that covers everything turns the work around: import everything, then delete the modes that do not work.

### Project History

I started the list in January 2012. At that time I used Picasso96 version 2.1 / 2.2, an Idek Iiyama MF-5017 monitor (15–40 kHz, 50–120 Hz) and a CyberVision64 with 4 MB. Later I used a Radeon 9250 PCI with 64 MB on a Mediator 4000D.

The values of the 60 Hz modes come from a VESA document with the standard default values. I compared them with the standard VGA driver of Windows and found them good. The remaining resolutions, which I needed with UAE under Amithlon in mind, follow typical Amiga resolutions such as 640×200. For these I found the values as defaults in the NVIDIA driver for Windows and used them.

I published the list on 20 January 2012 in the a1k.org forum. In the following years the thread kept coming back, and in December 2014 I counted about 245 downloads. Several users asked for widescreen modes (1280×720, 1600×900, 1920×1080, 1920×1200) and for a version for CyberGraphX. I have not extended the list with widescreen modes. The thread contains hints and examples from other users, see the notes below.

<!-- TODO: Project start 2012-01 was derived from the date of the forum post (2012-01-20). Confirm or correct it. -->
<!-- TODO: Years of the later hardware (Radeon 9250 PCI with Mediator 4000D) to be added. -->

### Technical Description

The list is a plain text file with 44 `mode` lines, which are 11 resolutions with four entries each, one for every colour depth. The four entries of a resolution are identical in their timings. Each line has this form (read in the usual X11 modeline order):

```
mode "640x480" 1 25.2 640 657 753 800 480 490 492 524 -hsync -vsync
```

These are the mode name, the entry number, the pixel clock in MHz, four horizontal values (visible, sync start, sync end, total), four vertical values in the same order, the sync polarities and, for some modes, `doublescan`. The `doublescan` option is set for 320×240, 320×200, 640×200 and 640×512.

The 60 Hz modes are the standard defaults that Windows uses for a TFT monitor at 60 Hz. For the four additional modes there are no 60 Hz standard settings. They use the basic 75 Hz settings of the NVIDIA drivers and are placed at the end of the list, so that they can be deleted without disturbing the rest of the list.

Calculated from the pixel clock and the totals (doublescan counted as double line count):

| Mode | Pixel clock | Horizontal | Vertical |
|---|---|---|---|
| 320×240 (doublescan) | 12.6 MHz | 31.5 kHz | 60.1 Hz |
| 640×480 | 25.2 MHz | 31.5 kHz | 60.1 Hz |
| 800×600 | 40.0 MHz | 37.9 kHz | 60.3 Hz |
| 1024×768 | 65.0 MHz | 48.4 kHz | 60.0 Hz |
| 1280×1024 | 108.0 MHz | 64.0 kHz | 60.0 Hz |
| 1600×1200 | 162.0 MHz | 75.0 kHz | 60.0 Hz |
| 2048×1536 | 267.0 MHz | 95.4 kHz | 60.0 Hz |
| 320×200 (doublescan) | 13.9 MHz | 33.4 kHz | 75.3 Hz |
| 640×200 (doublescan) | 27.9 MHz | 33.5 kHz | 75.5 Hz |
| 640×400 | 27.9 MHz | 33.5 kHz | 75.5 Hz |
| 640×512 (doublescan) | 67.5 MHz | 80.0 kHz | 75.0 Hz |

<details>
<summary>Timings of all 11 resolutions (entry 1; entries 2 to 4 are identical)</summary>

```
mode "320x240"   1 12.6  320 328 376 400    240 245 246 262    -hsync -vsync doublescan
mode "640x480"   1 25.2  640 657 753 800    480 490 492 524    -hsync -vsync
mode "800x600"   1 40.0  800 840 968 1056   600 601 605 628    +hsync +vsync
mode "1024x768"  1 65.0  1024 1048 1184 1344   768 771 777 806     -hsync -vsync
mode "1280x1024" 1 108.0 1280 1328 1440 1688   1024 1025 1028 1066  +hsync +vsync
mode "1600x1200" 1 162.0 1600 1664 1856 2160   1200 1201 1204 1250  +hsync +vsync
mode "2048x1536" 1 267.0 2048 2200 2424 2800   1536 1537 1540 1589  -hsync +vsync
mode "320x200"   1 13.9  320 336 368 416    200 200 202 222    -hsync +vsync doublescan
mode "640x200"   1 27.9  640 673 737 832    200 200 202 222    -hsync +vsync doublescan
mode "640x400"   1 27.9  640 673 737 832    400 400 404 444    -hsync +vsync
mode "640x512"   1 67.5  640 648 720 844    512 512 514 533    +hsync +vsync doublescan
```

</details>

### Features

- VESA timings for 60 Hz from 320×240 to 2048×1536
- Four colour depths per resolution (8, 16, 24 and 32 bit)
- Four additional 75 Hz modes for PC-Task and UAE (320×200, 640×200, 640×400, 640×512)
- One import instead of setting up every mode by hand
- Unsupported modes can be deleted afterwards without touching the rest

### Requirements

- Amiga with Picasso96 and an RTG graphics card supported by it
- Picasso96Mode for importing the list
- A TFT monitor for the 60 Hz modes; the 75 Hz modes are meant for PC-Task and UAE
- For the high resolutions, a graphics card with enough pixel clock and enough memory

### Installation and Usage

1. Load the settings file in Picasso96Mode with the menu.
2. Select the graphics card.
3. Choose "Erase All" in the requester that follows. This removes colour modes that the card does not support.
4. Check which modes work on your card and monitor, and delete the ones that do not.

<!-- TODO: Check the exact menu wording in Picasso96Mode and add the step for saving the settings. -->

### Known Limitations

- Depending on the graphics card or chip, some colour depths or refresh rates are not supported.
- Many Amiga graphics cards are older and do not have the pixel clock or the memory for the highest resolutions. Cards such as Voodoo and Radeon should handle all modes.
- Not all modes were tested on hardware. They are based on the VESA standard and on the defaults of the Windows and NVIDIA drivers.
- There are no 16:9 or 16:10 widescreen modes in the list.

### Version History

| Version | Date | Notes |
|---------|------|-------|
| Single version | 2012-01-20 | First and only release in the a1k.org forum; 60 Hz VESA modes from 320×240 to 2048×1536 and four additional 75 Hz modes |

---

## Deutsch

### Übersicht

P96 VESA Modes ist eine fertige Liste von Bildschirmmodi für Picasso96. Sie enthält die VESA-Standardtimings für 60 Hz von 320×240 bis 2048×1536, jeweils in vier Farbtiefen (8, 16, 24 und 32 Bit). Am Ende der Liste stehen vier zusätzliche Modi mit 75 Hz (320×200, 640×200, 640×400 und 640×512), die für PC-Task und UAE gedacht sind.

Die Liste wird einmal mit Picasso96Mode importiert. Modi, die eine bestimmte Grafikkarte nicht unterstützt, lassen sich danach einfach löschen. Die Auflösungen sind TFT-tauglich.

### Warum es entstand

Picasso96 erzeugte von sich aus keine VESA-Modi für alle vier Farbtiefen. Die Frage war, wie man schnell zu einem vollständigen, brauchbaren Satz von Modi kommt, ohne jeden Modus und jede Farbtiefe von Hand einzugeben. Meine Antwort war, die komplette Liste mitzuliefern und den Anwender löschen zu lassen, was nicht funktioniert. Das geht schneller, als die Liste Modus für Modus aufzubauen.

Die Liste sollte möglichst viele Geräte abdecken, deshalb enthält sie auch Modi, die über den Leistungsdaten mancher Monitore liegen. Ich konnte nicht alle Modi auf Hardware testen. Dass sie funktionieren, beruht auf dem Wissen über den VESA-Standard, nicht auf Tests.

Anders als HighGFX und HD720, die dem nativen ECS/AGA-Chipsatz Bildschirmmodi hinzufügen, ist P96 VESA Modes nur für RTG-Grafikkarten und Picasso96 gedacht.

### Hintergrund

Je nach Grafikkarte oder Chip werden einige Farbtiefen und einige Bildwiederholraten nicht unterstützt. Mit Picasso96 ist es mühsam, jede Auflösung für alle vier Farbtiefen von Hand einzurichten, und ein fehlender Modus fällt erst im Betrieb auf. Eine fertige Liste, die alles abdeckt, dreht die Arbeit um: erst alles importieren, dann die Modi löschen, die nicht funktionieren.

### Projektgeschichte

Ich habe die Liste im Januar 2012 begonnen. Damals nutzte ich Picasso96 in der Version 2.1 / 2.2, einen Idek Iiyama MF-5017 (15–40 kHz, 50–120 Hz) und eine CyberVision64 mit 4 MB. Später kam eine Radeon 9250 PCI mit 64 MB an einem Mediator 4000D dazu.

Die Werte der 60-Hz-Modi stammen aus einem VESA-Dokument mit den Standard-Defaultwerten. Ich habe sie mit dem Standard-VGA-Treiber von Windows verglichen und für gut befunden. Die übrigen Auflösungen, die ich mit Blick auf UAE unter Amithlon brauchte, orientieren sich an typischen Amiga-Auflösungen wie 640×200. Dafür habe ich die Werte als Defaults im NVIDIA-Treiber für Windows gefunden und verwendet.

Am 20. Januar 2012 habe ich die Liste im a1k.org-Forum veröffentlicht. In den folgenden Jahren kam der Thread immer wieder hoch, und im Dezember 2014 habe ich etwa 245 Downloads gezählt. Mehrere Nutzer wünschten sich Widescreen-Modi (1280×720, 1600×900, 1920×1080, 1920×1200) und eine Fassung für CyberGraphX. Ich habe die Liste nicht um Widescreen-Modi erweitert. Im Thread stehen Hinweise und Beispiele anderer Nutzer, siehe die Hinweise unten.

<!-- TODO: Projektbeginn 2012-01 wurde aus dem Datum des Forenbeitrags (2012-01-20) abgeleitet. Bestätigen oder korrigieren. -->
<!-- TODO: Jahre der späteren Hardware (Radeon 9250 PCI mit Mediator 4000D) ergänzen. -->

### Technische Beschreibung

Die Liste ist eine reine Textdatei mit 44 `mode`-Zeilen, das sind 11 Auflösungen mit je vier Einträgen, einem für jede Farbtiefe. Die vier Einträge einer Auflösung haben identische Timings. Jede Zeile hat diese Form (gelesen in der üblichen X11-Modeline-Reihenfolge):

```
mode "640x480" 1 25.2 640 657 753 800 480 490 492 524 -hsync -vsync
```

Das sind der Modusname, die Eintragsnummer, der Pixeltakt in MHz, vier horizontale Werte (sichtbar, Sync-Anfang, Sync-Ende, gesamt), vier vertikale Werte in derselben Reihenfolge, die Sync-Polaritäten und bei einigen Modi `doublescan`. Die Option `doublescan` ist bei 320×240, 320×200, 640×200 und 640×512 gesetzt.

Die 60-Hz-Modi sind die Standardwerte, die Windows für einen TFT-Monitor bei 60 Hz verwendet. Für die vier zusätzlichen Modi gibt es keine 60-Hz-Standardeinstellungen. Sie nutzen die Grundeinstellungen für 75 Hz aus den NVIDIA-Treibern und stehen am Ende der Liste, damit man sie löschen kann, ohne den Rest der Liste zu zerpflücken.

Aus Pixeltakt und Gesamtwerten berechnet (Doublescan als doppelte Zeilenzahl gerechnet):

| Modus | Pixeltakt | Horizontal | Vertikal |
|---|---|---|---|
| 320×240 (Doublescan) | 12,6 MHz | 31,5 kHz | 60,1 Hz |
| 640×480 | 25,2 MHz | 31,5 kHz | 60,1 Hz |
| 800×600 | 40,0 MHz | 37,9 kHz | 60,3 Hz |
| 1024×768 | 65,0 MHz | 48,4 kHz | 60,0 Hz |
| 1280×1024 | 108,0 MHz | 64,0 kHz | 60,0 Hz |
| 1600×1200 | 162,0 MHz | 75,0 kHz | 60,0 Hz |
| 2048×1536 | 267,0 MHz | 95,4 kHz | 60,0 Hz |
| 320×200 (Doublescan) | 13,9 MHz | 33,4 kHz | 75,3 Hz |
| 640×200 (Doublescan) | 27,9 MHz | 33,5 kHz | 75,5 Hz |
| 640×400 | 27,9 MHz | 33,5 kHz | 75,5 Hz |
| 640×512 (Doublescan) | 67,5 MHz | 80,0 kHz | 75,0 Hz |

<details>
<summary>Timings aller 11 Auflösungen (Eintrag 1; Einträge 2 bis 4 sind identisch)</summary>

```
mode "320x240"   1 12.6  320 328 376 400    240 245 246 262    -hsync -vsync doublescan
mode "640x480"   1 25.2  640 657 753 800    480 490 492 524    -hsync -vsync
mode "800x600"   1 40.0  800 840 968 1056   600 601 605 628    +hsync +vsync
mode "1024x768"  1 65.0  1024 1048 1184 1344   768 771 777 806     -hsync -vsync
mode "1280x1024" 1 108.0 1280 1328 1440 1688   1024 1025 1028 1066  +hsync +vsync
mode "1600x1200" 1 162.0 1600 1664 1856 2160   1200 1201 1204 1250  +hsync +vsync
mode "2048x1536" 1 267.0 2048 2200 2424 2800   1536 1537 1540 1589  -hsync +vsync
mode "320x200"   1 13.9  320 336 368 416    200 200 202 222    -hsync +vsync doublescan
mode "640x200"   1 27.9  640 673 737 832    200 200 202 222    -hsync +vsync doublescan
mode "640x400"   1 27.9  640 673 737 832    400 400 404 444    -hsync +vsync
mode "640x512"   1 67.5  640 648 720 844    512 512 514 533    +hsync +vsync doublescan
```

</details>

### Funktionen

- VESA-Timings für 60 Hz von 320×240 bis 2048×1536
- Vier Farbtiefen pro Auflösung (8, 16, 24 und 32 Bit)
- Vier zusätzliche 75-Hz-Modi für PC-Task und UAE (320×200, 640×200, 640×400, 640×512)
- Ein Import statt jeden Modus von Hand einzurichten
- Nicht unterstützte Modi lassen sich hinterher löschen, ohne den Rest anzufassen

### Voraussetzungen

- Amiga mit Picasso96 und einer davon unterstützten RTG-Grafikkarte
- Picasso96Mode zum Importieren der Liste
- Ein TFT-Monitor für die 60-Hz-Modi; die 75-Hz-Modi sind für PC-Task und UAE gedacht
- Für die hohen Auflösungen eine Grafikkarte mit ausreichendem Pixeltakt und genug Speicher

### Installation und Verwendung

1. Die Settings-Datei in Picasso96Mode über das Menü laden.
2. Die Grafikkarte auswählen.
3. Im folgenden Requester „Erase All“ wählen. Dadurch werden Farbmodi entfernt, die die Karte nicht unterstützt.
4. Prüfen, welche Modi auf der eigenen Karte und dem eigenen Monitor funktionieren, und die übrigen löschen.

<!-- TODO: Genauen Menütext in Picasso96Mode prüfen und den Schritt zum Speichern der Einstellungen ergänzen. -->

### Bekannte Einschränkungen

- Je nach Grafikkarte oder Chip werden einige Farbtiefen oder Bildwiederholraten nicht unterstützt.
- Viele Amiga-Grafikkarten sind älter und haben nicht den nötigen Pixeltakt oder genug Speicher für die höchsten Auflösungen. Karten wie Voodoo und Radeon sollten alle Modi verarbeiten.
- Nicht alle Modi wurden auf Hardware getestet. Sie beruhen auf dem VESA-Standard und auf den Defaults der Windows- und NVIDIA-Treiber.
- Die Liste enthält keine Widescreen-Modi im Format 16:9 oder 16:10.

### Versionsgeschichte

| Version | Datum | Beschreibung |
|---------|-------|--------------|
| Einzige Fassung | 2012-01-20 | Erste und einzige Veröffentlichung im a1k.org-Forum; 60-Hz-VESA-Modi von 320×240 bis 2048×1536 und vier zusätzliche 75-Hz-Modi |

---

## Gallery / Galerie

### Screenshots

*to be added / zu ergänzen*

<!-- TODO: Screenshots will be supplied by the author (e.g. Picasso96Mode with the imported list), to be placed in images/. -->

---

## Downloads

| File / Datei | Version | Date / Datum | Source / Quelle |
|---|---|---|---|
| [P96_VESA.LHA](downloads/P96_VESA.LHA) | Single version / Einzige Fassung | 2012-01 | This repository / Dieses Repository |

---

## References / Quellen

- a1k.org Forum – "Optimale P96-Monitoreinstellung (VESA 60 & 75 Hz)", project thread with 55 posts from 2012-01-20 to 2026-10-17: <https://www.a1k.org/forum/index.php?threads/30447/> (read from saved pages; links not checked / aus gespeicherten Seiten gelesen, Links nicht geprüft)
- Named in the thread as the likely source of the values (by the forum user Bluefeather; I only remember "a VESA document"): VESA Display Monitor Timing (DMT) standard, version 1.0, revision 11, 2007-05-01 / Im Thread vom Forennutzer Bluefeather als wahrscheinliche Quelle der Werte genannt (ich selbst erinnere nur „ein VESA-Dokument“): VESA Display Monitor Timing (DMT), Version 1.0, Revision 11, 2007-05-01
- Aminet, UMC by Chris Jones (tool for calculating your own modes, mentioned in the thread): <http://aminet.net/package/driver/video/umc>
- Picasso96 FAQ on the mouse pointer at the right screen edge, mentioned in the thread: <http://cd.textfiles.com/amigaformat/aformat-25-199803/Websites/Picasso96/FAQ.html>
- a1k.org Forum, further thread on the topic, pointed out in the thread: <https://www.a1k.org/forum/index.php?threads/68991/page-46#post-1675077> (content not checked / Inhalt nicht geprüft)

---

## Notes / Hinweise

**EN:** The thread contains contributions from other users, which I would like to mention here. Jasmin68k worked out a 1920×1080 mode with 256 colours for a Picasso IV and a Samsung SyncMaster 2494HM, and described how to cure a scrambled mouse pointer at the right screen edge. thorfdbg explained the timing values of a 1280×720 mode and the limits of the pixel clock on graphics cards. bubbob42 pointed out the Aminet tool UMC by Chris Jones for calculating your own modes. Bluefeather named the VESA DMT list as the source of the values and asked for 1920×1200. Rotzloeffel noted that widescreen settings are included in the driver of the VA2000. According to thorfdbg, the updates from Picasso96 version 3 onwards can create default modes themselves, which correspond to the VESA modes as far as possible. When I made the list in 2012, I used version 2.1 / 2.2.

**DE:** Im Thread stehen Beiträge anderer Nutzer, die ich hier erwähnen möchte. Jasmin68k hat einen 1920×1080-Modus mit 256 Farben für eine Picasso IV und einen Samsung SyncMaster 2494HM erarbeitet und beschrieben, wie man einen zerlegten Mauszeiger am rechten Bildrand behebt. thorfdbg hat die Timingwerte eines 1280×720-Modus erklärt und die Grenzen des Pixeltakts bei Grafikkarten. bubbob42 wies auf das Aminet-Tool UMC von Chris Jones zum Berechnen eigener Modi hin. Bluefeather nannte die VESA-DMT-Liste als Quelle der Werte und wünschte sich 1920×1200. Rotzloeffel merkte an, dass im Treiber der VA2000 Widescreen-Settings enthalten sind. Nach Angabe von thorfdbg können die Updates ab Picasso96 Version 3 Default-Modi selbst erzeugen, die soweit möglich den VESA-Modi entsprechen. Als ich die Liste 2012 erstellte, nutzte ich die Version 2.1 / 2.2.

---

<sub>Project page last updated / Seite zuletzt aktualisiert: 2026-12-20</sub>
