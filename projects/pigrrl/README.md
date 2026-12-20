# PiGRRL / Portable CD32 and C64DTV gaming system

> **EN:** PiGRRL is my portable gaming system, built from DIY handheld hardware around a Raspberry Pi Zero W. It runs a Batocera adapted for the Pi Zero, with my DTV64 Add-on and CD32 Add-on, so it plays Commodore 64 DTV and Amiga CD32 games.
>
> **DE:** PiGRRL ist mein tragbares Spielesystem, gebaut aus DIY-Handheld-Hardware rund um einen Raspberry Pi Zero W. Es läuft mit einem für den Pi Zero angepassten Batocera, mit meinem DTV64 Add-on und CD32 Add-on, und spielt so Commodore-64-DTV- und Amiga-CD32-Spiele.

## Release Information / Eckdaten

| | |
|---|---|
| **Project start / Projektbeginn** | 2018-06 (soldering; first post in the Recalbox forum on 2018-06-23 / Löten; erster Beitrag im Recalbox-Forum am 2018-06-23) |
| **First release / Erste Veröffentlichung** | 2018-06-23 (first post with photos in the Recalbox forum / erster Beitrag mit Fotos im Recalbox-Forum) |
| **Also known as / Auch bekannt als** | "PiGRRL (ZeroW)" (thread title / Threadtitel) |
| **Platform / Plattform** | Raspberry Pi Zero W with Batocera 5.21 / Raspberry Pi Zero W mit Batocera 5.21 |
| **Type / Art** | Hardware + Software (handheld gaming system) / Hardware + Software (Handheld-Spielesystem) |
| **Status** | Completed; it is played occasionally / Abgeschlossen; es wird gelegentlich gespielt |
| **Distribution / Verbreitung** | Recalbox forum (thread with photos), two videos on YouTube / Recalbox-Forum (Thread mit Fotos), zwei Videos auf YouTube |
| **Related projects / Verwandte Projekte** | [DTV64 Add-on](../dtv64addon/) · [CD32 Add-on](../cd32addon/) |


---

## English

### Overview

PiGRRL is a portable gaming system that I built from DIY handheld hardware, with a Raspberry Pi Zero W (the Zero with WLAN) as its heart. It runs a Batocera 5.21 that I adapted for the Pi Zero. Besides the SPI driver for the display, it carries my two add-ons: the [DTV64 Add-on](../dtv64addon/) for the Commodore 64 DTV and the [CD32 Add-on](../cd32addon/) for the Amiga CD32. It was finished successfully and is played occasionally.

### Why it was made

PiGRRL is a gaming system for my children. <!-- TODO: Bestätigen, dass der Hinweis auf die Kinder (ohne Namen) so auf die Seite darf. --> It carries the two add-ons and makes it possible to play C64 DTV and Amiga CD32 games on the go.

### Background

The name PiGRRL is not mine. It comes from Adafruit, the online shop that sells the matching DIY hardware. Adafruit's guide "PiGRRL Zero" turns a Raspberry Pi Zero into a portable game console with a 2.2 inch display (320 x 240 pixels) and 14 buttons, among them the D-pad, two shoulder buttons, Start, Select, A, B, X, Y and two extra buttons. In Adafruit's guide, the console runs RetroPie. In my build, it runs Batocera.

### Project History

On 2018-06-23, I opened the thread "PiGRRL (ZeroW)" in the Recalbox forum with a few words about a new project that needed some soldering, together with four photos. Substring wished me luck. Dragu planned a similar handheld with a Freeplay kit, and a short exchange about Recalbox on the Freeplay hardware followed; then Dragu said he would open his own thread so as not to take over mine.

On 2018-06-24, I wrote that all soldering work was done and that the next days were reserved for the software setup, with one more photo.

After a long silence, I wrote on 2019-01-09 that I had found time for the project again. Based on RB41/Batocera (Recalbox 4.1 and Batocera 5.21, related distributions with different version numbers), I had added the SPI driver for the display and both of my add-ons (C64DTV based on VICE and Amiga CD32 based on UAE4ARM). I planned to finish the GPIO buttons and the display FPS tweaking that weekend. I posted a video of an early test run: the hardware in test operation, still without a case.

Later, the device was finished with its case. A second video shows the finished device on a test run of DTV64 and CD32. <!-- TODO: Datum des zweiten Videos und der Fertigstellung ergänzen. -->

Today, the project is finished, and the device is played occasionally.

### Technical Description

**Hardware.** I followed the parts list of the Adafruit guide "PiGRRL Zero", with a Raspberry Pi Zero W. According to the guide, the list contains a 2.2 inch PiTFT display, a PowerBoost 1000C charger and boost converter with a 2000 mAh battery, tactile buttons and soft switches for the shoulder buttons, a slide switch, two gamepad circuit boards and a 3D-printed case. I bought a matching battery, and I got the case from Etsy instead of printing it. The guide also lists a USB WiFi adapter and a micro USB OTG adapter for the plain Pi Zero. The Zero W has WLAN built in.

**Software.** The system is a Batocera 5.21 for the Raspberry Pi Zero that I adapted. The changes concern, first of all, the SPI driver for the display (not by me), the DTV64 Add-on and the CD32 Add-on. The two add-ons were not new work for this device: they are the add-ons described on their own pages. <!-- TODO: Wie sind die GPIO-Tasten gelöst (Treiber, Skript, Konfiguration)? Wurde das FPS-Tweaking des Displays fertig, und welche Frameraten und Spiele laufen auf dem Pi Zero (besonders CD32)? -->

### Features

- A portable gaming system with a Raspberry Pi Zero W, battery powered
- An SPI display and buttons connected through the GPIO pins <!-- TODO: GPIO-Tasten bestätigen. -->
- Batocera 5.21, adapted for the Pi Zero
- C64 DTV emulation through the [DTV64 Add-on](../dtv64addon/) and Amiga CD32 emulation through the [CD32 Add-on](../cd32addon/)

### Requirements

To build a similar device, you need the parts of the Adafruit guide "PiGRRL Zero" (see above), a Raspberry Pi Zero W and a Batocera 5.21 adapted for it.

### Installation and Usage

There is no installation: PiGRRL is a personal build, played with its own buttons. <!-- TODO: Soll es einen Hinweis zur Bedienung geben (Tastenbelegung, Menü)? -->

### Known Limitations

- Adafruit notes that the Pi Zero is fairly slow compared to the Pi 2 or 3 and can emulate games up to the complexity of the NES. How well CD32 and DTV games run on it, is *zu ergänzen / to be added*.

### Version History

| Date | Notes |
|------|-------|
| 2018-06-23 | First post: new project, soldering |
| 2018-06-24 | All soldering done, software setup next |
| 2019-01-09 | Batocera adapted for the display with SPI driver, DTV64 Add-on and CD32 Add-on; early test run without case |
|  | Finished device with case, test run of DTV64 and CD32 |

---

## Deutsch

### Übersicht

PiGRRL ist ein tragbares Spielesystem, das ich aus DIY-Handheld-Hardware gebaut habe, mit einem Raspberry Pi Zero W (dem Zero mit WLAN) als Herz. Es läuft mit einem Batocera 5.21, das ich für den Pi Zero angepasst habe. Neben dem SPI-Treiber für das Display trägt es meine beiden Add-ons: das [DTV64 Add-on](../dtv64addon/) für den Commodore 64 DTV und das [CD32 Add-on](../cd32addon/) für die Amiga CD32. Es wurde erfolgreich fertiggestellt und wird gelegentlich gespielt.

### Warum es entstand

PiGRRL ist ein Spielesystem für meine Kinder. <!-- TODO: Bestätigen, dass der Hinweis auf die Kinder (ohne Namen) so auf die Seite darf. --> Es trägt die beiden Add-ons und macht es möglich, C64-DTV- und Amiga-CD32-Spiele unterwegs zu spielen.

### Hintergrund

Der Name PiGRRL stammt nicht von mir. Er kommt von Adafruit, dem Onlinehändler, der die passende DIY-Hardware vertreibt. Adafruits Anleitung „PiGRRL Zero“ macht aus einem Raspberry Pi Zero eine tragbare Spielkonsole mit einem 2,2-Zoll-Display (320 x 240 Pixel) und 14 Tasten, darunter Steuerkreuz, zwei Schultertasten, Start, Select, A, B, X, Y und zwei Zusatztasten. In Adafruits Anleitung läuft die Konsole mit RetroPie. In meinem Aufbau läuft sie mit Batocera.

### Projektgeschichte

Am 23. Juni 2018 habe ich im Recalbox-Forum den Thread „PiGRRL (ZeroW)“ eröffnet, mit ein paar Worten zu einem neuen Projekt, das etwas Löten brauchte, und vier Fotos. Substring wünschte mir Glück. Dragu plante einen ähnlichen Handheld mit einem Freeplay-Kit, und es folgte ein kurzer Austausch über Recalbox auf der Freeplay-Hardware; dann sagte Dragu, er werde einen eigenen Thread eröffnen, um meinen nicht zu übernehmen.

Am 24. Juni 2018 schrieb ich, dass alle Lötarbeiten erledigt waren und die nächsten Tage der Software-Einrichtung gehörten, mit einem weiteren Foto.

Nach langer Pause schrieb ich am 9. Januar 2019, dass ich wieder Zeit für das Projekt gefunden hatte. Auf Basis von RB41/Batocera (Recalbox 4.1 und Batocera 5.21, verwandte Distributionen mit unterschiedlichen Versionsnummern) hatte ich den SPI-Treiber für das Display und meine beiden Add-ons (C64DTV auf Basis von VICE und Amiga CD32 auf Basis von UAE4ARM) ergänzt. Ich wollte am Wochenende die GPIO-Tasten und das FPS-Tweaking des Displays fertigstellen. Ich stellte ein Video eines frühen Testlaufs ein: die Hardware im Testbetrieb, noch ohne Gehäuse.

Später wurde das Gerät mit Gehäuse fertiggestellt. Ein zweites Video zeigt das fertige Gerät bei einem Testlauf von DTV64 und CD32. <!-- TODO: Datum des zweiten Videos und der Fertigstellung ergänzen. -->

Heute ist das Projekt abgeschlossen, und das Gerät wird gelegentlich gespielt.

### Technische Beschreibung

**Hardware.** Ich bin nach der Bauteileliste der Adafruit-Anleitung „PiGRRL Zero“ vorgegangen, mit einem Raspberry Pi Zero W. Laut Anleitung enthält die Liste ein 2,2-Zoll-PiTFT-Display, einen PowerBoost 1000C als Lade- und Aufwärtswandler mit einem 2000-mAh-Akku, Tastschalter und Soft-Schalter für die Schultertasten, einen Schiebeschalter, zwei Gamepad-Platinen und ein 3D-gedrucktes Gehäuse. Den passenden Akku habe ich dazugekauft, und das Gehäuse habe ich mir über Etsy besorgt, statt es zu drucken. Die Anleitung nennt außerdem einen USB-WLAN-Adapter und einen Micro-USB-OTG-Adapter für den einfachen Pi Zero. Der Zero W hat WLAN eingebaut.

**Software.** Das System ist ein von mir angepasstes Batocera 5.21 für den Raspberry Pi Zero. Die Änderungen betreffen in erster Linie den SPI-Treiber für das Display (nicht von mir), das DTV64 Add-on und das CD32 Add-on. Die beiden Add-ons waren keine neue Arbeit für dieses Gerät: Es sind die Add-ons, die auf ihren eigenen Seiten beschrieben sind. <!-- TODO: Wie sind die GPIO-Tasten gelöst (Treiber, Skript, Konfiguration)? Wurde das FPS-Tweaking des Displays fertig, und welche Frameraten und Spiele laufen auf dem Pi Zero (besonders CD32)? -->

### Funktionen

- Ein tragbares Spielesystem mit Raspberry Pi Zero W, akkubetrieben
- Ein SPI-Display und Tasten, die über die GPIO-Pins angeschlossen sind <!-- TODO: GPIO-Tasten bestätigen. -->
- Batocera 5.21, für den Pi Zero angepasst
- C64-DTV-Emulation über das [DTV64 Add-on](../dtv64addon/) und Amiga-CD32-Emulation über das [CD32 Add-on](../cd32addon/)

### Voraussetzungen

Wer ein ähnliches Gerät bauen will, braucht die Teile der Adafruit-Anleitung „PiGRRL Zero“ (siehe oben), einen Raspberry Pi Zero W und ein dafür angepasstes Batocera 5.21.

### Installation und Verwendung

Es gibt keine Installation: PiGRRL ist ein Eigenbau und wird mit seinen eigenen Tasten gespielt. <!-- TODO: Soll es einen Hinweis zur Bedienung geben (Tastenbelegung, Menü)? -->

### Bekannte Einschränkungen

- Adafruit weist darauf hin, dass der Pi Zero im Vergleich zum Pi 2 oder 3 recht langsam ist und Spiele bis etwa zur Komplexität des NES emulieren kann. Wie gut CD32- und DTV-Spiele darauf laufen, ist *zu ergänzen / to be added*.

### Versionsgeschichte

| Datum | Beschreibung |
|-------|--------------|
| 2018-06-23 | Erster Beitrag: neues Projekt, Löten |
| 2018-06-24 | Alle Lötarbeiten erledigt, Software-Einrichtung folgt |
| 2019-01-09 | Batocera für das Display mit SPI-Treiber, DTV64 Add-on und CD32 Add-on angepasst; früher Testlauf ohne Gehäuse |
|  | Fertiges Gerät mit Gehäuse, Testlauf von DTV64 und CD32 |

---

## Hardware Documentation / Hardware-Dokumentation

| Item / Inhalt | Link |
|---|---|
| Adafruit guide "PiGRRL Zero": parts, circuit diagram, case files / Adafruit-Anleitung „PiGRRL Zero“: Bauteile, Schaltplan, Gehäusedateien | <https://learn.adafruit.com/pigrrl-zero> |
| Wiring and GPIO assignment of my build / Verdrahtung und GPIO-Belegung meines Aufbaus |  |

**EN:** I did not document the hardware myself. It follows the Adafruit guide, with a Raspberry Pi Zero W.

**DE:** Die Hardware habe ich nicht selbst dokumentiert. Sie folgt der Adafruit-Anleitung, mit einem Raspberry Pi Zero W.

<!-- TODO: GPIO-Belegung der Tasten deines Aufbaus ergänzen. Adafruit-Link nicht geprüft (über eine Suche gefunden, nicht vollständig gelesen). -->

---

## Gallery / Galerie

### Photos / Fotos

<!-- TODO: Fotos (reicht der Autor nach): das Gerät fertig mit Gehäuse, die Hardware ohne Gehäuse, die Lötarbeiten. Die fünf Fotos aus dem Thread sind beim Speichern der Seite nicht mitgekommen. Ablage in images/, Bildunterschrift mit Was und Jahr. -->

### Videos

- [Hardware in test operation, still without case / Hardware im Testbetrieb, noch ohne Gehäuse](https://www.youtube.com/watch?v=yA-7C5KO4Yk) (posted in the thread on 2019-01-09 / im Thread eingestellt am 2019-01-09)
- [Finished device with case, test run of DTV64 and CD32 / Fertiges Gerät mit Gehäuse, Testlauf von DTV64 und CD32](https://www.youtube.com/watch?v=U8VKKMSy28I) (date *zu ergänzen / to be added*)

<!-- TODO: Videos nicht geprüft (Abruf war von hier aus nicht möglich), Beschreibungen nach deinen Angaben. -->

---

## Downloads

There is no download of my adapted Batocera. The original Batocera 5.21 should still be available online. / Ein Download meines angepassten Batocera existiert nicht. Das originale Batocera 5.21 dürfte noch im Netz zu finden sein.

<!-- TODO: Original-Batocera 5.21: Link ergänzen (Verfügbarkeit nicht geprüft, "sicherlich noch im Netz" nach deiner Angabe). -->

---

## References / Quellen

- Recalbox forum, thread "PiGRRL (ZeroW)", started by me on 2018-06-23, with my post of 2019-01-09: <https://forum.recalbox.com/topic/14483/pigrrl-zerow>; archived copy in the Internet Archive: <https://web.archive.org/web/20190723113657/https://forum.recalbox.com/topic/14483/pigrrl-zerow> / Recalbox-Forum, Thread „PiGRRL (ZeroW)“, von mir begonnen am 2018-06-23, mit meinem Beitrag vom 2019-01-09; archivierte Kopie im Internet Archive
- Adafruit, guide "PiGRRL Zero" by Ruiz Brothers: <https://learn.adafruit.com/pigrrl-zero> / Adafruit, Anleitung „PiGRRL Zero“ von Ruiz Brothers
- Video of the hardware in test operation, without case: <https://www.youtube.com/watch?v=yA-7C5KO4Yk> / Video der Hardware im Testbetrieb, ohne Gehäuse
- Video of the finished device with case: <https://www.youtube.com/watch?v=U8VKKMSy28I> / Video des fertigen Geräts mit Gehäuse
- [DTV64 Add-on](../dtv64addon/) and [CD32 Add-on](../cd32addon/) in this archive / [DTV64 Add-on](../dtv64addon/) und [CD32 Add-on](../cd32addon/) in diesem Archiv

<!-- TODO: Links nicht geprüft (forum.recalbox.com, web.archive.org und YouTube waren von hier aus nicht abrufbar; der Adafruit-Link stammt aus einer Suche; die Texte wurden vom Autor als gespeicherte Seiten bereitgestellt). -->

---

## Notes / Hinweise

**EN:** Thanks to Adafruit for the name, the DIY hardware and the guide, and to Substring, voljega and Dragu for the encouragement and the exchange in the thread. The author of the SPI display driver: *zu ergänzen / to be added*.

**DE:** Dank an Adafruit für den Namen, die DIY-Hardware und die Anleitung und an Substring, voljega und Dragu für die Ermutigung und den Austausch im Thread. Der Urheber des SPI-Display-Treibers: *zu ergänzen / to be added*.

<!-- TODO: Dankesliste bestätigen. -->

---

<sub>Project page last updated / Seite zuletzt aktualisiert: 2026-12-20</sub>
