# USB Mod / DVD drive with integrated front USB port

> **EN:** USB Mod is a front USB port for my Amiga 4000 that sits in the bezel of the DVD drive. It uses the third of the three USB ports of the Deneb card and a short USB extension cable, so the original Amiga 4000 case does not have to be worked on mechanically.
>
> **DE:** USB Mod ist ein Front-USB-Anschluss für meinen Amiga 4000, der in der Blende des DVD-Laufwerks sitzt. Er nutzt den dritten der drei USB-Anschlüsse der Deneb-Karte und ein kurzes USB-Verlängerungskabel, sodass das originale Amiga-4000-Gehäuse nicht mechanisch bearbeitet werden muss.

## Release Information / Eckdaten

| | |
|---|---|
| **Project start / Projektbeginn** | 2010-12 |
| **First release / Erste Veröffentlichung** | 2010-12-11 (A1K forum: showcase thread of my Amiga 4000 / Showroom-Thread meines Amiga 4000) |
| **Latest version / Aktuelle Version** | – |
| **Platform / Plattform** | Amiga 4000 with Deneb USB card / Amiga 4000 mit Deneb-USB-Karte |
| **Type / Art** | Hardware (modification / Umbau) |
| **Status** | Completed / Abgeschlossen |
| **Distribution / Verbreitung** | A1K forum thread; no download / A1K-Forenthread; kein Download |
| **License / Lizenz** | Free to use, anyone may rebuild it / Frei verwendbar, jeder darf es nachbauen |
| **Related projects / Verwandte Projekte** | [Realtek8139 Mod](../rtl8139mod/) · [DONOP](../donop/) (April Fools' joke / April-Scherz) |

---

## English

### Overview

The Deneb is a USB card for the Zorro slots of my Amiga 4000. It has three USB ports. Two of them are brought out on a header and run to the bracket of the LAN card, see [Realtek8139 Mod](../rtl8139mod/). The third port is a USB port on the Deneb itself. A short USB extension cable connects it to the DVD drive, where it ends as a port in the bezel of the drive. The cable runs through the drive.

This gives the Amiga 4000 a front USB port without any mechanical work on the original case. Only the bezel of the DVD drive has been modified. A USB stick in the port does not keep the drive tray from opening.

### Why it was made

I wanted a front USB port for my Amiga 4000 without spoiling the front panel of the case. The third USB port of the Deneb was still available, and the DVD drive sits right at the front. So I worked on the bezel of the drive instead of the case. The original Amiga 4000 case stays untouched.

### Background

The two other ports of the Deneb were already used: they run to the bracket of the LAN card. The third one was the only one left for a front connection. The Deneb is a Zorro III card, and in my machine it sits in a slot row with a PCI card. In April 2010, I had shown a fake USB port as an April Fools' joke, see [DONOP](../donop/). Unlike that joke, this port really works.

### Project History

**11 December 2010.** In my posts about the rebuild of the machine I wrote that the third USB port of the Deneb had been smiling at me: a front USB port for the Amiga 4000 without spoiling the bezel. So I worked on the bezel of the DVD drive and led the cable through the drive. The test run was about two hours old at that time.

**12 December 2010.** A forum member liked the solution with the USB port in the DVD bezel.

**19 December 2010.** I showed the modified DVD drive. For the screws, I drilled two holes with a 3 mm drill. The rest was drilled with a 5 mm drill and worked with a file, and I cleaned it with fine sandpaper in the end. I thought the connector had turned out very tidy. The drawer opens without problems even with a USB stick inserted. Another member wrote that the connector looks as if the drive had come that way from the factory.

**2 January 2011.** I noted in the thread that the small black item at the front of the DVD drive is the 4 GB stick that I use as a USB disk, with about 6 MB/s.

**3 January 2011.** To the question about the tools for the opening I answered: drill, file and sandpaper.

**June 2012.** In the specification of my machine in my second showcase thread, I listed the LG DVD drive with the front USB mod.

### Technical Description

- **Deneb.** The card has three USB ports. Two of them are brought out on a header and run to the bracket of the LAN card ([Realtek8139 Mod](../rtl8139mod/)). The third is a USB port on the Deneb card itself.
- **Extension cable.** A short USB extension cable connects the third port with the DVD drive. The cable is led through the drive and ends as a port in the bezel.
- **Bezel.** The opening for the port in the bezel of the DVD drive is made with a drill and a file. Two holes of 3 mm are for the screws. The rest is drilled with 5 mm and filed, and cleaned with fine sandpaper.
- **Drive.** The drive is an LG DVD-ROM drive. I can no longer determine the exact model.
- **Speed.** With a 4 GB stick, I get about 6 MB/s as a USB disk. In December 2010, I noted that the Deneb itself runs in DMA mode at over 6.5 MB/s.

### Features

- Front USB port in the bezel of the DVD drive
- No mechanical work on the original Amiga 4000 case
- Uses the third USB port of the Deneb and a short USB extension cable
- The drive tray still opens with a USB stick inserted
- Tested with a 4 GB stick at about 6 MB/s

### Requirements

- Amiga 4000 with a Deneb USB card (three USB ports)
- A DVD drive whose bezel can be worked on (mine: an LG DVD-ROM)
- A short USB extension cable and a USB socket for the bezel
- Drill (3 mm and 5 mm), file and fine sandpaper

### Known Limitations

- Only one of the three USB ports of the Deneb is free for the front connection.
- The bezel of the drive is worked mechanically (drilling and filing).
- The model of the LG DVD-ROM drive can no longer be determined, and the type of the socket is not documented here.

---

## Deutsch

### Übersicht

Die Deneb ist eine USB-Karte für die Zorro-Slots meines Amiga 4000. Sie hat drei USB-Anschlüsse. Zwei davon sind über einen Header herausgeführt und laufen zum Blech der LAN-Karte, siehe [Realtek8139 Mod](../rtl8139mod/). Der dritte Anschluss ist ein USB-Port auf der Deneb selbst. Ein kurzes USB-Verlängerungskabel verbindet ihn mit dem DVD-Laufwerk, wo er als Anschluss in der Blende des Laufwerks endet. Das Kabel läuft durch das Laufwerk.

So bekommt der Amiga 4000 einen Front-USB-Anschluss, ohne dass am originalen Gehäuse mechanisch gearbeitet wird. Verändert wurde nur die Blende des DVD-Laufwerks. Ein eingesteckter USB-Stick hindert die Schublade des Laufwerks nicht am Öffnen.

### Warum es entstand

Ich wollte für meinen Amiga 4000 einen Front-USB-Anschluss, ohne die Front des Gehäuses zu verderben. Der dritte USB-Anschluss der Deneb war noch verfügbar, und das DVD-Laufwerk sitzt direkt an der Front. Also habe ich die Blende des Laufwerks bearbeitet statt das Gehäuse. Das originale Amiga-4000-Gehäuse bleibt unberührt.

### Hintergrund

Die beiden anderen Anschlüsse der Deneb waren schon belegt: Sie laufen zum Blech der LAN-Karte. Der dritte war der einzige, der für einen Front-Anschluss übrig war. Die Deneb ist eine Zorro-III-Karte und sitzt in meinem Rechner in einer Slotreihe mit einer PCI-Karte. Im April 2010 hatte ich einen falschen USB-Anschluss als Aprilscherz gezeigt, siehe [DONOP](../donop/). Anders als dieser Scherz funktioniert dieser Anschluss wirklich.

### Projektgeschichte

**11. Dezember 2010.** In meinen Beiträgen zum Umbau des Rechners schrieb ich, dass mich der dritte USB-Anschluss der Deneb angelächelt hat: Front-USB am Amiga 4000, ohne die Blende zu verderben. Also habe ich die Blende des DVD-Laufwerks bearbeitet und das Kabel durch das Laufwerk geführt. Der Testlauf war zu der Zeit etwa zwei Stunden her.

**12. Dezember 2010.** Ein Forenmitglied lobte die Lösung mit dem USB-Anschluss in der DVD-Blende.

**19. Dezember 2010.** Ich habe das modifizierte DVD-Laufwerk gezeigt. Für die Schrauben habe ich zwei Löcher mit einem 3-mm-Bohrer gebohrt. Den Rest habe ich mit einem 5-mm-Bohrer angebohrt und mit einer Feile bearbeitet, am Ende mit feinem Schleifpapier gereinigt. Ich fand den Anschluss sehr ordentlich gelungen. Die Schublade geht auch mit eingestecktem USB-Stick problemlos auf. Ein anderes Mitglied schrieb, der Anschluss sehe aus, als wäre das Laufwerk ab Werk so.

**2. Januar 2011.** Ich habe im Thread notiert, dass das kleine schwarze Teil an der Front des DVD-Laufwerks der 4-GB-Stick ist, den ich als USB-Platte mit etwa 6 MB/s verwende.

**3. Januar 2011.** Auf die Frage nach dem Werkzeug für die Öffnung antwortete ich: Bohrmaschine, Feile und Schleifpapier.

**Juni 2012.** In der Ausstattungsliste meines Rechners in meinem zweiten Showroom-Thread habe ich das LG-DVD-Laufwerk mit dem Front-USB-Mod aufgeführt.

### Technische Beschreibung

- **Deneb.** Die Karte hat drei USB-Anschlüsse. Zwei davon sind über einen Header herausgeführt und laufen zum Blech der LAN-Karte ([Realtek8139 Mod](../rtl8139mod/)). Der dritte ist ein USB-Port auf der Deneb-Karte selbst.
- **Verlängerungskabel.** Ein kurzes USB-Verlängerungskabel verbindet den dritten Anschluss mit dem DVD-Laufwerk. Das Kabel ist durch das Laufwerk geführt und endet als Anschluss in der Blende.
- **Blende.** Die Öffnung für den Anschluss in der Blende des DVD-Laufwerks ist mit Bohrer und Feile gemacht. Zwei Löcher mit 3 mm sind für die Schrauben. Der Rest ist mit 5 mm gebohrt, gefeilt und mit feinem Schleifpapier gereinigt.
- **Laufwerk.** Das Laufwerk ist ein LG-DVD-ROM-Laufwerk. Das genaue Modell kann ich nicht mehr bestimmen.
- **Geschwindigkeit.** Mit einem 4-GB-Stick komme ich als USB-Platte auf etwa 6 MB/s. Im Dezember 2010 habe ich notiert, dass die Deneb selbst im DMA-Modus mit über 6,5 MB/s läuft.

### Funktionen

- Front-USB-Anschluss in der Blende des DVD-Laufwerks
- Keine mechanische Arbeit am originalen Amiga-4000-Gehäuse
- Nutzt den dritten USB-Anschluss der Deneb und ein kurzes USB-Verlängerungskabel
- Die Schublade des Laufwerks öffnet auch mit eingestecktem USB-Stick
- Getestet mit einem 4-GB-Stick bei etwa 6 MB/s

### Voraussetzungen

- Amiga 4000 mit einer Deneb-USB-Karte (drei USB-Anschlüsse)
- Ein DVD-Laufwerk, dessen Blende sich bearbeiten lässt (bei mir: ein LG-DVD-ROM)
- Ein kurzes USB-Verlängerungskabel und eine USB-Buchse für die Blende
- Bohrer (3 mm und 5 mm), Feile und feines Schleifpapier

### Bekannte Einschränkungen

- Nur einer der drei USB-Anschlüsse der Deneb ist für die Front-Verbindung frei.
- Die Blende des Laufwerks wird mechanisch bearbeitet (Bohren und Feilen).
- Das Modell des LG-DVD-ROM-Laufwerks lässt sich nicht mehr bestimmen, und der Typ der Buchse ist hier nicht dokumentiert.

---

## Gallery / Galerie

### Photos / Fotos

<!-- TODO: Der Autor reicht Fotos nach, Ablage in images/. Vorschläge: (1) Front des DVD-Laufwerks mit dem USB-Anschluss in der Blende, (2) die bearbeitete Blende (Öffnung und Schraublöcher), (3) das Kabel durch das Laufwerk bis zur Deneb, (4) die Deneb mit den drei Anschlüssen, (5) Laufwerk mit eingestecktem Stick und geöffneter Schublade. -->

---

## References / Quellen

- A1K forum, showcase thread "A4000D - Blizzard4030 - Cybervision64 4MB (Ratte)":

<https://www.a1k.org/forum/index.php?threads/11780/>

  - Post #86, 2010-12-11, rebuild and front USB in the DVD bezel: <https://www.a1k.org/forum/index.php?threads/11780/post-389386>
  - Post #87, 2010-12-12, praise for the solution: <https://www.a1k.org/forum/index.php?threads/11780/post-389411>
  - Post #90, 2010-12-19, photo and tools: <https://www.a1k.org/forum/index.php?threads/11780/post-391376>
  - Post #97, 2011-01-02, 4 GB stick as USB disk: <https://www.a1k.org/forum/index.php?threads/11780/post-394824>
  - Post #106, 2011-01-03, answer on the tools: <https://www.a1k.org/forum/index.php?threads/11780/post-395044>

- A1K forum, showcase thread "A4oooD/o6o - 1oo MHz (Ratte)", post #1, 2012-06-03, specification: <https://www.a1k.org/forum/index.php?threads/32293/post-523904>

---

## Notes / Hinweise

**EN:** In my thanks list of 11 December 2010 I thanked Michael and Chris for the Deneb and the ZorRAM. Under OS 3.9, DVDs can be read out of the box with the CD filesystem, which I mentioned in the same post, because many people do not know it. Please be careful when you drill and file the bezel. As always, I accept no liability for damage.

**DE:** In meiner Dankesliste vom 11. Dezember 2010 habe ich Michael und Chris für die Deneb und die ZorRAM bedankt. Unter OS 3.9 lassen sich DVDs ab Werk mit dem CD-Filesystem lesen, was ich im selben Beitrag erwähnt habe, weil es vielen Leuten nicht bekannt ist. Bitte beim Bohren und Feilen der Blende vorsichtig sein. Ich übernehme wie immer keine Haftung für Schäden.

---

<sub>Project page last updated / Seite zuletzt aktualisiert: 2026-12-12</sub>
