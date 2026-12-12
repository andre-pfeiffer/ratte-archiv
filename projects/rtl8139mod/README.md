# Realtek8139 Mod / Hardware modification for Realtek network cards

> **EN:** Realtek8139 Mod is a small modification in my Amiga 4000: the two USB ports of the Deneb are brought out on a header and connected by cable to the slot bracket of a cheap Netgear network card with a Realtek 8139D chip. LAN and USB now share one bracket, and a Zorro card and a PCI card sit in one slot row.
>
> **DE:** Realtek8139 Mod ist ein kleiner Umbau in meinem Amiga 4000: Die beiden USB-Ports der Deneb werden über einen Header herausgeführt und per Kabel mit dem Slotblech einer günstigen Netgear-Netzwerkkarte mit Realtek-8139D-Chip verbunden. LAN und USB teilen sich jetzt ein Blech, und eine Zorro-Karte und eine PCI-Karte sitzen in einer Slotreihe.

## Release Information / Eckdaten

| | |
|---|---|
| **Project start / Projektbeginn** | 2010-08 |
| **First release / Erste Veröffentlichung** | 2010-08-05 (A1K forum: showcase thread of my Amiga 4000 / Showroom-Thread meines Amiga 4000) |
| **Latest version / Aktuelle Version** | – |
| **Platform / Plattform** | Amiga PCI (my Amiga 4000 with Mediator / mein Amiga 4000 mit Mediator) |
| **Type / Art** | Hardware (modification / Umbau) |
| **Status** | Completed / Abgeschlossen |
| **Distribution / Verbreitung** | A1K forum thread; no download / A1K-Forenthread; kein Download |
| **License / Lizenz** | Free: anyone may rebuild it / Frei: Jeder darf es nachbauen |
| **Related projects / Verwandte Projekte** | [USB Mod](../usbmod/) |

<!-- TODO Übersicht (projects/README.md): Die Beschreibung "Hardware modification for Realtek network cards" trifft den Inhalt kaum. Vorschlag: "Combined slot bracket: LAN port and two USB ports on one bracket, Zorro and PCI card in one slot row." -->

---

## English

### Overview

In my Amiga 4000, PCI cards and Zorro cards sit in the same slot rows. The Deneb is a Zorro III card with USB ports, and a short Zorro card and a PCI card can share one row. What annoyed me was the waste of slot-bracket space. So I made one combined bracket: the two USB ports of the Deneb are brought out on a header on the Deneb, and a cable carries them to the bracket of a Netgear PCI network card with a Realtek 8139D chip. On that bracket sit the LAN port and the two USB ports together.

The mod is only about the combined slot bracket. The card was a 10 euro card that was still in my drawer, and its colour even matched the Deneb.

### Why it was made

I could not live with the waste of slot-bracket space. The goal was a more efficient layout of the expansion cards: two expansions on one slot-bracket level (Zorro and PCI) and the USB ports combined with the LAN port on one bracket. This keeps another bracket free. In my case, the upper bracket is reserved for guests, which means hobby cards.

### Background

In the Amiga 4000 with the Mediator, the PCI cards and the Zorro cards each sit on their own bus. In January 2011 I wrote in the forum that short Zorro cards and PCI cards can therefore be put in one row without problems. This is the basis of the modification: the Zorro card (Deneb) and the PCI card (network card) sit in one slot row and share one bracket for their connectors.

### Project History

**5 August 2010.** I posted the card configuration of my Amiga 4000: Mediator with a 512 MB window in Zorro III slot 1, the Radeon in PCI slot 1, the network card (RTL8139D) in PCI slot 3, the ZorRAM in Zorro III slot 2 and the Deneb in Zorro III slot 3. On the same day I wrote about a small optimisation: a network card for 10 euro was still lying in my drawer, its colour matched the Deneb, and a PCI slot was still free. I extended the LAN bracket by two USB ports, and they fit exactly. It took me another hour in the basement. The cable from the manufacturer was too long, so I adapted its length a little.

**11 December 2010.** In my posts about the rebuild of the machine I showed the result: I could not live with the waste of slot-bracket space, so I installed a Netgear PCI card with the Realtek 8139D chip, with LAN and USB on one slot bracket. The upper bracket stays free for guests.

**January 2011.** In reply to a forum member I wrote that PCI and Zorro are independent on the bus, so short Zorro cards and PCI cards can be mounted in one row.

**June 2012.** In the specification of the machine in my second showcase thread, I listed the card as Realtek 8139C (the chip on the card is an 8139D) and noted that the other USB ports share the slot with the LAN.

The modification was a single conversion. There were no versions, only the cable length was adapted a little.

### Technical Description

1. **Header on the Deneb.** The two USB ports of the Deneb are made accessible as a header on the Deneb.
2. **Cable.** A connecting cable leads the two ports from the header to the bracket of the LAN card. The cable that came with the parts was too long, so I adapted its length.
3. **Bracket.** I drilled, sawed and filed the original slot bracket of the LAN card in my basement. For this, I unscrewed the LAN card first, so that only the bracket was worked on and the card could not be damaged. The bracket now carries the two USB sockets in addition to the RJ45 port, and they fit exactly.
4. **Network card.** I used one card, a Netgear PCI network card with a Realtek 8139D chip. It sits in a PCI slot of the Mediator, in the same row as the Deneb.
5. **Insulation.** The back of the card is protected against short circuits with a thin plastic foil, in case a Zorro card is ever plugged in above it.

### Features

- LAN port and two USB ports on one slot bracket
- Zorro card (Deneb) and PCI card (network card) in one slot row
- Wasted slot-bracket space is saved, another bracket stays free
- One cheap network card
- Back of the card insulated with a thin plastic foil
- Cable length adapted, no new parts needed beyond the sockets and the cable

### Requirements

- Amiga 4000 with a Mediator PCI busboard
- Deneb USB card (Zorro III) with the two ports on a header
- A PCI network card with a Realtek 8139 chip (mine is a Netgear card with the 8139D)
- Two USB sockets for the bracket and a connecting cable
- Drill, saw and file for the bracket, and a thin plastic foil for insulation

### Known Limitations

- I built it with one card, so I did not test other network cards.
- The pinout of the header and the exact cutouts of the bracket are not documented here.
- The project is only about the combined bracket. Drivers and the network configuration are not covered.

---

## Deutsch

### Übersicht

In meinem Amiga 4000 sitzen PCI-Karten und Zorro-Karten in denselben Slotreihen. Die Deneb ist eine Zorro-III-Karte mit USB-Ports, und eine kurze Zorro-Karte und eine PCI-Karte können sich eine Reihe teilen. Mich störte die Platzverschwendung am Slotblech. Also habe ich ein gemeinsames Blech gebaut: Die beiden USB-Ports der Deneb werden an einem Header auf der Deneb herausgeführt, und ein Kabel führt sie zum Blech einer Netgear-PCI-Netzwerkkarte mit Realtek-8139D-Chip. Auf diesem Blech sitzen der LAN-Port und die beiden USB-Ports zusammen.

Es geht nur um das kombinierte Slotblech. Die Karte war eine 10-Euro-Karte, die noch in meiner Schublade lag, und ihre Farbe passte sogar zur Deneb.

### Warum es entstand

Mit der Platzverschwendung am Slotblech konnte ich nicht leben. Das Ziel war ein effizienterer Aufbau der Erweiterungskarten: zwei Erweiterungen auf einer Slotblech-Ebene (Zorro und PCI) und die USB-Ports zusammen mit dem LAN-Port auf einem Blech. So bleibt ein weiteres Blech frei. Bei mir ist das obere Blech für Besuch reserviert, also für Bastelkarten.

### Hintergrund

Im Amiga 4000 mit dem Mediator sitzen die PCI-Karten und die Zorro-Karten jeweils an einem eigenen Bus. Im Januar 2011 habe ich im Forum geschrieben, dass sich kurze Zorro-Karten und PCI-Karten deshalb problemlos in einer Reihe einsetzen lassen. Das ist die Grundlage des Umbaus: Die Zorro-Karte (Deneb) und die PCI-Karte (Netzwerkkarte) sitzen in einer Slotreihe und teilen sich ein Blech für ihre Anschlüsse.

### Projektgeschichte

**5. August 2010.** Ich habe die Kartenkonfiguration meines Amiga 4000 gepostet: Mediator mit 512-MB-Fenster in Zorro-III-Slot 1, die Radeon in PCI-Slot 1, die Netzwerkkarte (RTL8139D) in PCI-Slot 3, die ZorRAM in Zorro-III-Slot 2 und die Deneb in Zorro-III-Slot 3. Am selben Tag schrieb ich über eine kleine Optimierung: Eine Netzwerkkarte für 10 Euro lag noch in meiner Schublade, ihre Farbe passte zur Deneb, und ein PCI-Slot war noch frei. Ich habe das LAN-Blech um zwei USB-Ports erweitert, und sie passen genau. Es hat mich wieder eine Stunde im Keller gekostet. Das Kabel des Herstellers war zu lang, also habe ich seine Länge etwas angepasst.

**11. Dezember 2010.** In meinen Beiträgen zum Umbau des Rechners habe ich das Ergebnis gezeigt: Mit der Platzverschwendung am Slotblech konnte ich nicht leben, also habe ich eine Netgear-PCI-Karte mit dem Realtek-8139D-Chip verbaut, mit LAN und USB an einem Slotblech. Das obere Blech bleibt für Besuch frei.

**Januar 2011.** Einem Forenmitglied habe ich geantwortet, dass PCI und Zorro am Bus eigenständig sind und sich kurze Zorro-Karten und PCI-Karten in einer Reihe montieren lassen.

**Juni 2012.** In der Ausstattungsliste meines zweiten Showroom-Threads habe ich die Karte als Realtek 8139C aufgeführt (der Chip auf der Karte ist ein 8139D) und notiert, dass die übrigen USB-Ports sich den Slot mit dem LAN teilen.

Der Umbau war eine einzige Änderung. Es gab keine Versionen, nur die Kabellänge wurde etwas angepasst.

### Technische Beschreibung

1. **Header auf der Deneb.** Die beiden USB-Ports der Deneb werden als Header auf der Deneb abgreifbar gemacht.
2. **Kabel.** Ein Anschlusskabel führt die beiden Ports vom Header zum Blech der LAN-Karte. Das Kabel, das zu den Teilen gehörte, war zu lang, also habe ich seine Länge angepasst.
3. **Blech.** Ich habe das originale Slotblech der LAN-Karte im Keller gebohrt, gesägt und gefeilt. Dafür habe ich die LAN-Karte vorher abgeschraubt, damit nur das Blech bearbeitet wurde und die Karte keinen Schaden nehmen konnte. Das Blech trägt jetzt zusätzlich zum RJ45-Port die beiden USB-Buchsen, und sie passen genau.
4. **Netzwerkkarte.** Ich habe eine Karte verwendet, eine Netgear-PCI-Netzwerkkarte mit Realtek-8139D-Chip. Sie sitzt in einem PCI-Slot des Mediator, in derselben Reihe wie die Deneb.
5. **Isolation.** Die Rückseite der Karte ist mit einer dünnen Kunststofffolie gegen Kurzschlüsse geschützt, falls darüber einmal eine Zorro-Karte eingesteckt wird.

### Funktionen

- LAN-Port und zwei USB-Ports auf einem Slotblech
- Zorro-Karte (Deneb) und PCI-Karte (Netzwerkkarte) in einer Slotreihe
- Verschwendeter Platz am Slotblech wird gespart, ein weiteres Blech bleibt frei
- Eine günstige Netzwerkkarte
- Rückseite der Karte mit dünner Kunststofffolie isoliert
- Kabellänge angepasst, keine neuen Teile außer den Buchsen und dem Kabel

### Voraussetzungen

- Amiga 4000 mit Mediator-PCI-Busboard
- Deneb-USB-Karte (Zorro III) mit den beiden Ports auf einem Header
- Eine PCI-Netzwerkkarte mit Realtek-8139-Chip (meine ist eine Netgear-Karte mit dem 8139D)
- Zwei USB-Buchsen für das Blech und ein Anschlusskabel
- Bohrer, Säge und Feile für das Blech sowie eine dünne Kunststofffolie zur Isolation

### Bekannte Einschränkungen

- Ich habe es mit einer Karte gebaut, andere Netzwerkkarten habe ich also nicht getestet.
- Die Pinbelegung des Headers und die genauen Ausschnitte im Blech sind hier nicht dokumentiert.
- Das Projekt betrifft nur das kombinierte Blech. Treiber und Netzwerkkonfiguration sind nicht Teil davon.

---

## Gallery / Galerie

### Photos / Fotos

<!-- TODO: Der Autor reicht Fotos nach, Ablage in images/. Vorschläge: (1) kombiniertes Slotblech von außen (RJ45 und zwei USB-Buchsen), (2) Header auf der Deneb mit Kabel, (3) beide Karten in einer Reihe im Rechner, (4) Gesamtansicht der Slotreihe. -->

---

## References / Quellen

- A1K forum, showcase thread "A4000D - Blizzard4030 - Cybervision64 4MB (Ratte)":

<https://www.a1k.org/forum/index.php?threads/11780/>

  - Post #78, 2010-08-05, card configuration: <https://www.a1k.org/forum/index.php?threads/11780/post-360603>
  - Post #79, 2010-08-05, network card and bracket with two USB ports: <https://www.a1k.org/forum/index.php?threads/11780/post-360634>
  - Post #86, 2010-12-11, rebuild with LAN and USB on one bracket: <https://www.a1k.org/forum/index.php?threads/11780/post-389386>
  - Post #106, 2011-01-03, PCI and Zorro in one row: <https://www.a1k.org/forum/index.php?threads/11780/post-395044>

- A1K forum, showcase thread "A4oooD/o6o - 1oo MHz (Ratte)", post #1, 2012-06-03, specification: <https://www.a1k.org/forum/index.php?threads/32293/post-523904>

---

## Notes / Hinweise

**EN:** Please be careful with the USB header and the cable. As always, I accept no liability for damage.

**DE:** Bitte bei Header und Kabel vorsichtig sein. Ich übernehme wie immer keine Haftung für Schäden.

---

<sub>Project page last updated / Seite zuletzt aktualisiert: 2026-12-12</sub>
