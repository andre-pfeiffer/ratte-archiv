# DTV64 Modding / Flashing and modifying the C64 DTV

> **EN:** DTV64 Modding is my work on the C64 DTV, the joystick with a built-in C64 and games: a second joystick port as the flash connection, a custom ROM, and a beginner's guide with a safe flashing method based on a rescue image.
>
> **DE:** DTV64 Modding ist meine Arbeit am C64 DTV, dem Joystick mit eingebautem C64 und Spielen: ein zweiter Joystick-Port als Flash-Anschluss, ein eigenes Custom-ROM und eine Anleitung für Einsteiger mit einer sicheren Flash-Methode auf Basis eines Rescue-Images.

## Release Information / Eckdaten

| | |
|---|---|
| **Project start / Projektbeginn** | 2012-06 (first flash of my custom ROM at the powerless #4 meeting on 2012-06-22 / erstes Flashen meines Custom-ROMs auf dem Treffen powerless #4 am 2012-06-22) |
| **First release / Erste Veröffentlichung** | 2013-04-13 (guide "DTV64 flashen für Anfänger", A1K forum / Anleitung „DTV64 flashen für Anfänger“, A1K-Forum) |
| **Latest version / Aktuelle Version** | no version number given; guide with safe variant and rescue image (2013-04-13) / keine Versionsnummer angegeben; Anleitung mit sicherer Variante und Rescue-Image (2013-04-13) |
| **Platform / Plattform** | C64 DTV (PAL, DTV2) |
| **Type / Art** | Hardware + Software; Guide / Anleitung |
| **Status** | Completed; my device is waiting for a restoration / Abgeschlossen; mein Gerät wartet auf eine Restaurierung |
| **Distribution / Verbreitung** | A1K forum, Hardware section (guide, rescue image as attachment) / A1K-Forum, Bereich Hardware (Anleitung, Rescue-Image als Anhang) |
| **License / Lizenz** | Rescue image: free to use; custom ROM: contains games under copyright, not free, not part of the archive / Rescue-Image: frei verwendbar; Custom-ROM: enthält urheberrechtlich geschützte Spiele, nicht frei, nicht im Archiv |
| **Original / Vorlage** | Modification options documented at the time (main source named in the guide: DTV Wiki); the tools DTVTrans, DTVTrans Plus, DTVSlimtro and DTVFSEdit are by others (authors *zu ergänzen / to be added*) / Damals dokumentierte Modifikationsmöglichkeiten (in der Anleitung genannte Hauptquelle: DTV-Wiki); die Werkzeuge DTVTrans, DTVTrans Plus, DTVSlimtro und DTVFSEdit stammen von anderen (Urheber *zu ergänzen / to be added*) |
| **Related projects / Verwandte Projekte** | [DTV64 Add-on](../dtv64addon/) · [PiGRRL](../pigrrl/) |


---

## English

### Overview

The C64 DTV is a joystick with a built-in C64 and a set of games. Its 2 MB flash memory can be rewritten. DTV64 Modding is my work on a PAL DTV2: I gave it a connector for joystick port 2, which is the link to a PC for flashing, I built a custom ROM with games of my choice, and I wrote a guide for beginners.

The guide also describes a safe variant. A rescue image protects the sensitive boot block of the flash memory, so that an interrupted flash does not leave the stick dead. The guide appeared as "DTV64 flashen für Anfänger" in the A1K forum on 2013-04-13.

### Why it was made

A1200ERC gave me the device as a hardware donation at the RCT, the RetroComputerTreff. What interested me were the modification options that were documented at the time and that could turn the stick into an almost complete C64. Above all, it was the fun of trying things out. The built-in games were not what I wanted, so better ones had to replace them.

The aim was that the function becomes complete while the housing stays a stick, with two joystick ports and a keyboard connection. The keyboard was only ever connected internally and temporarily, at solder points: I once crashed the stick and could repair it only with a keyboard. Afterwards, everything went back into the housing, and only the second joystick port gives away the modifications.

This is not a new hardware development. The flashing method and the tools come from others and are documented in the DTV Wiki. My own contributions are the guide for beginners, the safe variant with the rescue image, and my custom ROM.

### Background

At the time, the DTV Wiki documented how the stick can be flashed from a PC through joystick port 2. The risk is in the flash process: if it is interrupted at the wrong moment and the stick is switched off, nothing works any more. In that case, only a keyboard mod and typing in DTVTrans by hand helps. This happened to me: I could repair my stick only with a keyboard.

Other routes were discussed in the thread. A SD2IEC with the TULF tool lets you remove and add games from an SD card and leaves the boot area untouched, which is less risky. Others expanded the stick with a keyboard, an IEC port and further joystick ports. I wanted full function but kept the stick housing. The names of those who contributed ideas are in the notes below.

### Project History

A1200ERC gave me the stick as a hardware donation at an RCT meeting. I no longer know the date. The first step was the connector for joystick port 2, the hardware side of the project. I no longer know when I soldered it either.

The project start of 2012-06 is the powerless #4 meeting in June 2012. The thread for it was opened on 2012-06-22, and my photos of the meeting followed on 2012-06-24. That is where I flashed the stick for the first time, on the evening of 2012-06-22. On that evening, I typed in the BASIC loader for the custom ROM twice, using the joystick and the on-screen keyboard. That is why I wrote later in the guide that typing by hand is tedious and that the PC can do the typing with DTVTrans Plus. I wrote this down myself in the powerless thread on 2026-10-29, while linking to the guide.

I built the custom ROM at the time, and it is still in use today. Afterwards, I played games such as Choplifter, River Raid and H.E.R.O. on the TV.

At some point, I crashed the stick and could repair it only with a keyboard, which I connected temporarily to solder points inside. I no longer know when that was. Afterwards, everything went back into the housing; only the second joystick port gives away the modifications.

On 2013-04-13, I posted the guide "DTV64 flashen für Anfänger" in the Hardware section of the A1K forum. It covers the hardware side (joystick port 2), the software, reading the original flash, building an image, testing it in VICE and flashing. At the end of the first post, I had offered a more elaborate but safer variant. After CrazyIcecap pointed out that a method that leaves the boot area untouched is less risky, I posted the safe variant the same day, with the rescue image as an attachment (`rescue_bin.lha`, 21 kB). The thread had 15 posts on that day.

My idea for DTVTrans was that it should install such a small rescue block by itself, erase all blocks, program the upper blocks first and the boot block last. This would need changes only in the PC program, not on the stick. I had neither the time nor the x86 knowledge to do it. A port for the Amiga with a GUI would have been fun, but I had no time for that either.

Operating the stick with just a joystick inspired me later to use the DTV64 as the emulation basis for Recalbox and Batocera, a distribution that also has to work without a keyboard (see [DTV64 Add-on](../dtv64addon/)). The add-on also went into [PiGRRL](../pigrrl/), a handheld project based on Recalbox and Batocera.

Today, the custom ROM is still in use. The PAL DTV2 is waiting for a restoration. I want to unpack it again, and I now have a nice small screen for it.

### Technical Description

**Flash layout.** The flash memory has 2 MB ($000000 to $1FFFFF), organised in 32 blocks of 64 kB.

- **First block ($000000 to $00FFFF):** the C64 ROM (kernal, BASIC and character set). DTVTrans normally does not touch it, and beginners have no need to.
- **Second block ($010000 to $01FFFF):** boot code, directory and the first program data. This block is the sensitive one.
- **From $020000 on:** the program data (the games). Errors here do no harm to the stick itself.

**Flashing.** The stick is flashed through joystick port 2. You need a data cable (the pinout is in the DTV Wiki) and a PC with a parallel port. The PC programs run under Windows; `directio_fixed` allows direct access to the parallel port. The steps in short:

1. DTVTrans enables the port on the PC.
2. Reset the stick and move the joystick until a file list appears instead of the normal start (a back door of the developers). From there, you start `basicprompt`, which resets the C64 and provides a virtual keyboard operated with the joystick.
3. DTVTrans Plus "types" a small BASIC listing for you (`boot.txt`), until "WAITING..." appears on the TV. From then on, there is a real data transfer with checksums.
4. Two further programs (`mlboot_joy2.prg` and `dtvtrans_joy2.prg`) turn the stick into a command receiver for the PC.
5. The original flash is read out and saved as an image.
6. With DTVFSEdit, a new image is built: the three-part C64 ROM is taken from the old image, DTVSlimtro (a new menu for the games) and the games of your choice are added.
7. The new image is tested in VICE. If you want to change the stick again later, it needs `basicprompt` and DTVTrans in the image, or it can no longer receive anything.
8. The image is flashed with `sync`, which compares it with the current content of the stick.

**Safe variant (rescue image).** If a flash fails while the stick is still switched on, do not switch it off. With the reset button and fire, DTVTrans on the stick can be restarted, as long as it is still in RAM. For a really safe procedure, the boot block is protected:

1. With DTVFSEdit, build a rescue image: the C64 ROM, DTVSlimtro and the BASIC listing from `boot.txt` (which receives and starts DTVTrans), saved as `AUTOSTART`. The rest stays empty.
2. Flash the rescue image first. From then on, block $010000 to $01FFFF is a closed system: the stick can be switched off at any time and always returns to "WAITING...". As a side effect, the flash process erases all areas, so the next flash only has to program the cells.
3. Make a copy of the rescue image, delete everything from $020000 to $1FFFFF in a hex editor, and paste in the range $020000 to $1FFFFF from the final image. The result is 2 MB again, with the ROMs, the safe boot block and the game data.
4. Flash this image against the rescue image. If something goes wrong now, it does not matter: try again.
5. Last of all, replace the safe boot block with the final one. The two images differ only in $010000 to $01FFFF. These 64 kB are the one critical step, but this is better than 30 critical blocks.

<details>
<summary>Command overview / Befehlsübersicht (as in the guide of 2013-04-13, shortened / wie in der Anleitung vom 2013-04-13, gekürzt)</summary>

The file names are those of the original guide.

| Step | Command |
|---|---|
| Enable the port on the PC | `dtvtrans c` |
| Let the PC type the boot listing | `dtvtrans type cbm/boot.txt` |
| Load the first helper program | `dtvtrans boot cbm/mlboot_joy2.prg` |
| Load the second helper program | `dtvtrans boot cbm/dtvtrans_joy2.prg` |
| Read the original flash (raw, 2 MB) | `dtvtrans -r rd r0x000000-0x200000 complete_flash_image.bin` |
| Flash a new image | `dtvtrans -f sync current_flash_image.bin new_flash_image.bin` |
| Flash the rescue image | `dtvtrans -f sync current_flash_image.bin rescue.bin` |
| Flash the data against the rescue image | `dtvtrans -f sync rescue.bin new_flash_image.bin` |
| Activate the final boot block | `dtvtrans -f sync new_flash_image.bin final_flash.img` |

In `-r rd r0x...`, `-r` stands for "raw", `rd` for "read", and `r0x...` is the flash ROM address (only `0x...` would be a RAM dump).

</details>

<!-- TODO: Technische Beschreibung gegen das Original prüfen (Thread 37521, Beiträge #1 und #5). Offen: Inhalt von rescue_bin.lha (heißt die Datei darin rescue.bin?), Reihenfolge der Dateinamen bei den sync-Befehlen. -->

### Features

- Joystick port 2 as the connection for flashing the stick from a PC, in the original stick housing
- A beginner's guide from backing up the original to a finished flash
- Your own flash images with the C64 ROM, the DTVSlimtro menu and games of your choice
- Safe flashing: a rescue image keeps the boot block intact until the final step
- My own custom ROM (not published)

### Requirements

- A C64 DTV (mine is a PAL DTV2)
- A connector for joystick port 2 on the stick and a data cable (pinout in the DTV Wiki); soldering skills
- For emergencies: a PS/2 keyboard, connected temporarily to solder points inside the stick, to type in DTVTrans by hand
- A PC with a parallel port, running Windows, with `directio_fixed`, DTVTrans Plus, DTVSlimtro and DTVFSEdit
- VICE, a current version, to test the images (it can also emulate the DTV)
- For the safe variant: a hex editor (I use Tiny HexEditor)
- Full batteries in the stick during flashing, which can take a while

### Installation and Usage

The way from a plain stick to your own flash image is described in the technical description above. For a first flash, I recommend the safe variant with the rescue image.

**Warning.** Flashing can leave the stick unusable if it is interrupted in the boot block. If a PS/2 keyboard is connected, the guide warns that the stick should run on rechargeable cells of 1.2 V, because at 6 V the keyboard can be damaged or may not work properly. Please be careful, and only do this if you know what you are doing. As always, I accept no liability for damage.

### Known Limitations

- An interrupted flash in the boot block ($010000 to $01FFFF) can make the stick unusable. The safe variant with the rescue image avoids this risk.
- The guide thread assumes about 100 flash cycles for the chip. With 2 MB per flash this is a lot of games, but not unlimited.
- A forum user (boing4000, R.I.P.) wrote that the NTSC version of the stick cannot be flashed. I have not verified this; my device is a PAL DTV2.
- The tools are from 2013 and run on Windows with a parallel port. Tested systems: *zu ergänzen / to be added*
- My custom ROM is not published, so there is no ready-made image to flash.

### Version History

| Version | Date | Notes |
|---------|------|-------|
| no number given | 2012-06-22 | First flash of my custom ROM at powerless #4 (not published) |
| no number given | 2013-04-13 | Guide "DTV64 flashen für Anfänger" with the steps from backup to flashing; the same day: safe variant with the rescue image (`rescue_bin.lha`, 21 kB) |

---

## Deutsch

### Übersicht

Der C64 DTV ist ein Joystick mit eingebautem C64 und einer Reihe von Spielen. Sein 2-MB-Flash-Speicher lässt sich neu beschreiben. DTV64 Modding ist meine Arbeit an einem PAL-DTV2: Ich habe ihm einen Anschluss für Joystick-Port 2 gegeben, der die Verbindung zu einem PC zum Flashen herstellt, ein Custom-ROM mit Spielen meiner Wahl gebaut und eine Anleitung für Einsteiger geschrieben.

Die Anleitung beschreibt auch eine sichere Variante. Ein Rescue-Image schützt den empfindlichen Bootblock des Flash-Speichers, sodass ein abgebrochener Flash-Vorgang den Stick nicht tot zurücklässt. Die Anleitung erschien am 13. April 2013 als „DTV64 flashen für Anfänger“ im A1K-Forum.

### Warum es entstand

A1200ERC hat mir das Gerät auf dem RCT, dem RetroComputerTreff, als Hardwarespende geschenkt. Mich interessierten die damals dokumentierten Modifikationsmöglichkeiten, mit denen sich aus dem Stick ein nahezu vollwertiger C64 machen ließ. Vor allem war es die Lust am Ausprobieren. Die eingebauten Spiele waren nicht das, was ich wollte, also sollten bessere an ihre Stelle treten.

Das Ziel war, dass die Funktion vollständig wird und das Gehäuse ein Stick bleibt, mit zwei Joystick-Ports und einem Tastaturanschluss. Die Tastatur hing nur intern und vorübergehend an Lötpunkten: Ich hatte den Stick einmal zum Absturz gebracht und konnte ihn nur mit einer Tastatur reparieren. Danach ist alles wieder im Gehäuse gelandet, und nur der zweite Joystick-Port verrät die Umbauten.

Es ist keine neue Hardwareentwicklung. Die Flash-Methode und die Werkzeuge stammen von anderen und sind im DTV-Wiki dokumentiert. Mein eigener Beitrag sind die Anleitung für Einsteiger, die sichere Variante mit dem Rescue-Image und mein Custom-ROM.

### Hintergrund

Das DTV-Wiki dokumentierte damals, wie sich der Stick über Joystick-Port 2 von einem PC aus flashen lässt. Das Risiko liegt im Flash-Vorgang: Wird er im falschen Moment unterbrochen und der Stick ausgeschaltet, geht nichts mehr. Dann helfen nur noch ein Tastaturmod und das Eintippen von DTVTrans von Hand. Das ist mir selbst passiert: Ich konnte meinen Stick nur mit einer Tastatur reparieren.

Im Thread wurden andere Wege besprochen. Mit einem SD2IEC und dem Werkzeug TULF lassen sich Spiele von einer SD-Karte entfernen und hinzufügen, wobei der Bootbereich unangetastet bleibt, was weniger riskant ist. Andere haben den Stick mit Tastatur, IEC-Port und weiteren Joystick-Ports ausgebaut. Ich wollte die volle Funktion, aber das Stick-Gehäuse behalten. Die Namen derer, die Ideen beigesteuert haben, stehen unten bei den Hinweisen.

### Projektgeschichte

A1200ERC hat mir den Stick auf einem RCT-Treffen als Hardwarespende geschenkt. Das Datum weiß ich nicht mehr. Der erste Schritt war der Anschluss für Joystick-Port 2, die Hardwareseite des Projekts. Wann ich ihn angelötet habe, weiß ich ebenfalls nicht mehr.

Der Projektbeginn 2012-06 ist das Treffen powerless #4 im Juni 2012. Der Thread dazu wurde am 22. Juni 2012 eröffnet, meine Fotos vom Treffen folgten am 24. Juni 2012. Dort habe ich den Stick am Abend des 22. Juni 2012 zum ersten Mal geflasht. An diesem Abend habe ich den BASIC-Loader für das Custom-ROM zweimal eingetippt, mit dem Joystick und der Bildschirmtastatur. Deshalb steht später in der Anleitung, dass das Eintippen von Hand mühsam ist und der PC mit DTVTrans Plus das Tippen übernehmen kann. Das habe ich am 29. Oktober 2026 selbst im powerless-Thread geschrieben und dabei auf die Anleitung verlinkt.

Das Custom-ROM habe ich damals gebaut, und es ist bis heute im Einsatz. Danach habe ich auf dem Fernseher Spiele wie Choplifter, River Raid und H.E.R.O. gespielt.

Irgendwann habe ich den Stick zum Absturz gebracht und konnte ihn nur mit einer Tastatur reparieren, die ich vorübergehend an Lötpunkte im Inneren angeschlossen habe. Wann das war, weiß ich nicht mehr. Danach ist alles wieder im Gehäuse gelandet; nur der zweite Joystick-Port verrät die Umbauten.

Am 13. April 2013 habe ich die Anleitung „DTV64 flashen für Anfänger“ im Bereich Hardware des A1K-Forums eingestellt. Sie behandelt die Hardwareseite (Joystick-Port 2), die Software, das Auslesen des Original-Flash, das Bauen eines Images, den Test in VICE und das Flashen. Am Ende des ersten Beitrags hatte ich eine aufwendigere, aber sicherere Variante angeboten. Nachdem CrazyIcecap darauf hingewiesen hatte, dass ein Verfahren, das den Bootbereich unangetastet lässt, weniger riskant ist, habe ich die sichere Variante am selben Tag nachgereicht, mit dem Rescue-Image als Anhang (`rescue_bin.lha`, 21 kB). Der Thread hatte an diesem Tag 15 Beiträge.

Meine Idee für DTVTrans war, dass es einen solchen kleinen Rescue-Block selbst installiert, alle Blöcke löscht, zuerst die oberen Blöcke programmiert und zuletzt den Bootblock. Dafür wären nur Änderungen im PC-Programm nötig, nicht auf dem Stick. Mir fehlten dafür Zeit und x86-Kenntnisse. Ein Amiga-Port mit GUI wäre lustig gewesen, aber auch dafür hatte ich keine Zeit.

Die Bedienung des Sticks nur mit einem Joystick hat mich später dazu inspiriert, den DTV64 als Emulationsgrundlage für Recalbox und Batocera zu verwenden, eine Distribution, die ebenfalls ohne Tastatur auskommen muss (siehe [DTV64 Add-on](../dtv64addon/)). Das Add-on kam auch in [PiGRRL](../pigrrl/) zum Einsatz, einem Handheld-Projekt auf Basis von Recalbox und Batocera.

Heute ist das Custom-ROM weiter im Einsatz. Der PAL-DTV2 wartet auf eine Restaurierung. Ich möchte ihn wieder auspacken, und ich habe inzwischen einen schönen kleinen Bildschirm dafür.

### Technische Beschreibung

**Flash-Aufbau.** Der Flash-Speicher hat 2 MB ($000000 bis $1FFFFF), aufgeteilt in 32 Blöcke zu je 64 kB.

- **Erster Block ($000000 bis $00FFFF):** das C64-ROM (Kernal, BASIC und Zeichensatz). DTVTrans fasst ihn normalerweise nicht an, und Einsteiger brauchen das auch nicht.
- **Zweiter Block ($010000 bis $01FFFF):** Bootcode, Verzeichnis und die ersten Programmdaten. Dieser Block ist der empfindliche.
- **Ab $020000:** die Programmdaten (die Spiele). Fehler hier schaden dem Stick selbst nicht.

**Flashen.** Der Stick wird über Joystick-Port 2 geflasht. Dazu braucht man ein Datenkabel (die Belegung steht im DTV-Wiki) und einen PC mit Parallelport. Die PC-Programme laufen unter Windows; `directio_fixed` erlaubt den direkten Zugriff auf den Parallelport. Die Schritte in Kürze:

1. DTVTrans schaltet den Port am PC frei.
2. Den Stick zurücksetzen und den Joystick bewegen, bis statt des normalen Starts eine Dateiliste erscheint (eine Hintertür der Entwickler). Von dort startet man `basicprompt`, das den C64 zurücksetzt und eine virtuelle Tastatur bereitstellt, die man mit dem Joystick bedient.
3. DTVTrans Plus „tippt“ ein kleines BASIC-Listing (`boot.txt`) für einen, bis auf dem Fernseher „WAITING...“ erscheint. Von da an gibt es eine echte Datenübertragung mit Prüfsummen.
4. Zwei weitere Programme (`mlboot_joy2.prg` und `dtvtrans_joy2.prg`) machen den Stick zum Befehlsempfänger für den PC.
5. Der Original-Flash wird ausgelesen und als Image gesichert.
6. Mit DTVFSEdit wird ein neues Image gebaut: Das dreiteilige C64-ROM wird aus dem alten Image übernommen, dazu kommen DTVSlimtro (ein neues Menü für die Spiele) und die Spiele nach Wahl.
7. Das neue Image wird in VICE getestet. Wer den Stick später noch einmal ändern will, braucht `basicprompt` und DTVTrans im Image, sonst kann er nichts mehr empfangen.
8. Das Image wird mit `sync` geflasht, das es mit dem aktuellen Inhalt des Sticks abgleicht.

**Sichere Variante (Rescue-Image).** Geht ein Flash-Vorgang schief, solange der Stick noch eingeschaltet ist, darf man ihn nicht ausschalten. Mit Reset-Taster und Feuer lässt sich DTVTrans auf dem Stick neu starten, solange es noch im RAM steht. Für ein wirklich sicheres Vorgehen wird der Bootblock geschützt:

1. Mit DTVFSEdit ein Rescue-Image bauen: das C64-ROM, DTVSlimtro und das BASIC-Listing aus `boot.txt` (das DTVTrans empfängt und startet), gespeichert als `AUTOSTART`. Der Rest bleibt leer.
2. Das Rescue-Image zuerst flashen. Ab dann ist der Bereich $010000 bis $01FFFF ein abgeschlossenes System: Der Stick lässt sich jederzeit ausschalten und springt beim Einschalten wieder auf „WAITING...“. Als Nebeneffekt löscht dieser Vorgang alle Bereiche, sodass der nächste Flash-Vorgang die Zellen nur noch programmieren muss.
3. Eine Kopie des Rescue-Images anlegen, darin mit einem Hex-Editor alles von $020000 bis $1FFFFF löschen und aus dem finalen Image den Bereich $020000 bis $1FFFFF einfügen. Das Ergebnis hat wieder 2 MB, mit den ROMs, dem sicheren Bootblock und den Spieldaten.
4. Dieses Image gegen das Rescue-Image flashen. Geht jetzt etwas schief, ist das egal: neuer Versuch.
5. Ganz am Ende den sicheren Bootblock durch den endgültigen ersetzen. Die beiden Images unterscheiden sich nur in $010000 bis $01FFFF. Diese 64 kB sind der eine kritische Schritt, aber das ist besser als 30 kritische Blöcke.

<details>
<summary>Befehlsübersicht / Command overview (wie in der Anleitung vom 2013-04-13, gekürzt / as in the guide of 2013-04-13, shortened)</summary>

Die Dateinamen sind die der ursprünglichen Anleitung.

| Schritt | Befehl |
|---|---|
| Port am PC freischalten | `dtvtrans c` |
| PC das Boot-Listing tippen lassen | `dtvtrans type cbm/boot.txt` |
| Erstes Hilfsprogramm laden | `dtvtrans boot cbm/mlboot_joy2.prg` |
| Zweites Hilfsprogramm laden | `dtvtrans boot cbm/dtvtrans_joy2.prg` |
| Original-Flash auslesen (raw, 2 MB) | `dtvtrans -r rd r0x000000-0x200000 complete_flash_image.bin` |
| Neues Image flashen | `dtvtrans -f sync current_flash_image.bin new_flash_image.bin` |
| Rescue-Image flashen | `dtvtrans -f sync current_flash_image.bin rescue.bin` |
| Daten gegen das Rescue-Image flashen | `dtvtrans -f sync rescue.bin new_flash_image.bin` |
| Endgültigen Bootblock aktivieren | `dtvtrans -f sync new_flash_image.bin final_flash.img` |

Bei `-r rd r0x...` steht `-r` für „raw“, `rd` für „read“ und `r0x...` für die Flash-ROM-Adresse (nur `0x...` wäre ein RAM-Dump).

</details>

### Funktionen

- Joystick-Port 2 als Anschluss, um den Stick von einem PC aus zu flashen, im ursprünglichen Stick-Gehäuse
- Eine Anleitung für Einsteiger, von der Sicherung des Originals bis zum fertigen Flash
- Eigene Flash-Images mit C64-ROM, DTVSlimtro-Menü und Spielen nach Wahl
- Sicheres Flashen: Ein Rescue-Image hält den Bootblock bis zum letzten Schritt intakt
- Mein eigenes Custom-ROM (nicht veröffentlicht)

### Voraussetzungen

- Ein C64 DTV (meiner ist ein PAL-DTV2)
- Ein Anschluss für Joystick-Port 2 am Stick und ein Datenkabel (Belegung im DTV-Wiki); Lötkenntnisse
- Für den Notfall: eine PS/2-Tastatur, vorübergehend an Lötpunkte im Inneren des Sticks angeschlossen, um DTVTrans von Hand einzutippen
- Ein PC mit Parallelport unter Windows, mit `directio_fixed`, DTVTrans Plus, DTVSlimtro und DTVFSEdit
- VICE in einer aktuellen Version, um die Images zu testen (es emuliert auch den DTV)
- Für die sichere Variante: ein Hex-Editor (ich verwende Tiny HexEditor)
- Volle Batterien im Stick während des Flashens, das kann etwas dauern

### Installation und Verwendung

Der Weg vom einfachen Stick zum eigenen Flash-Image steht oben in der technischen Beschreibung. Für das erste Flashen empfehle ich die sichere Variante mit dem Rescue-Image.

**Warnung.** Das Flashen kann den Stick unbrauchbar machen, wenn es im Bootblock unterbrochen wird. Wird eine PS/2-Tastatur angeschlossen, warnt die Anleitung: Der Stick soll dann mit Akkus zu je 1,2 V laufen, weil die Tastatur bei 6 V kaputtgehen oder nicht richtig funktionieren kann. Bitte Vorsicht, und nur nachmachen, wenn man weiß, was man tut. Ich übernehme wie immer keine Haftung für Schäden.

### Bekannte Einschränkungen

- Ein unterbrochener Flash-Vorgang im Bootblock ($010000 bis $01FFFF) kann den Stick unbrauchbar machen. Die sichere Variante mit dem Rescue-Image vermeidet dieses Risiko.
- Der Anleitungs-Thread geht von etwa 100 Flash-Zyklen für den Chip aus. Bei 2 MB pro Flash-Vorgang sind das viele Spiele, aber nicht unbegrenzt.
- Ein Forennutzer (boing4000, R.I.P.) schrieb, dass sich die NTSC-Version des Sticks nicht flashen lässt. Das habe ich nicht überprüft; mein Gerät ist ein PAL-DTV2.
- Die Werkzeuge stammen von 2013 und laufen unter Windows mit Parallelport. Getestete Systeme: *zu ergänzen / to be added*
- Mein Custom-ROM ist nicht veröffentlicht, ein fertiges Image zum Flashen gibt es also nicht.

### Versionsgeschichte

| Version | Datum | Beschreibung |
|---------|-------|--------------|
| keine Nummer angegeben | 2012-06-22 | Erstes Flashen meines Custom-ROMs auf powerless #4 (nicht veröffentlicht) |
| keine Nummer angegeben | 2013-04-13 | Anleitung „DTV64 flashen für Anfänger“ mit den Schritten von der Sicherung bis zum Flashen; am selben Tag: sichere Variante mit dem Rescue-Image (`rescue_bin.lha`, 21 kB) |

---

## Hardware Documentation / Hardware-Dokumentation

| Item / Inhalt | Link |
|---|---|
| Pinout / Anschlussbelegung (data cable, joystick port 2 / Datenkabel, Joystick-Port 2) | see the DTV Wiki pages below / siehe DTV-Wiki-Seiten unten |
| Temporary keyboard connection at solder points (emergency) / Vorübergehender Tastaturanschluss an Lötpunkten (Notfall) | see the DTV Wiki pages below / siehe DTV-Wiki-Seiten unten |
| Solder points of the C64 DTV / Lötpunkte des C64 DTV | [C64DTV_solderpoints.jpg](https://web.archive.org/web/20110207104858/http://picobay.com/dtv_wiki/index.php?title=Image:C64DTV_solderpoints.jpg) |

**EN:** I did not document the pinout and the solder points myself. I took them from the C64 DTV Hacking Wiki and other pages about the DTV64. Archived copies from the Internet Archive:

**DE:** Die Belegung und die Lötpunkte habe ich nicht selbst dokumentiert. Ich habe sie aus dem C64 DTV Hacking Wiki und von anderen Seiten zum DTV64 übernommen. Archivierte Kopien im Internet Archive:

- [C64 DTV Hacking Wiki](https://web.archive.org/web/20071011034024/http://picobay.com/dtv_wiki/index.php?title=C64_DTV_Hacking_Wiki)
- [DTV Mods](https://web.archive.org/web/20071213181141/http://picobay.com/dtv_wiki/index.php?title=DTV_Mods)
- [DTV Utilities](https://web.archive.org/web/20071213191920/http://picobay.com/dtv_wiki/index.php?title=DTV_Utilities)

**EN:** The chart of the board ("C64DTV V2 pinout chart", © MadModder) labels the pads of the DTV2 board, among them the keyboard pads `KBClk` and `KBData`, the joystick pads `JoyA0` to `JoyA4` and `JoyB0` to `JoyB4`, the IEC pads and `nReset`. I do not copy the chart into this archive and link to the wiki instead.

**DE:** Die Tafel der Platine („C64DTV V2 pinout chart“, © MadModder) beschriftet die Lötpunkte der DTV2-Platine, darunter die Tastaturpunkte `KBClk` und `KBData`, die Joystickpunkte `JoyA0` bis `JoyA4` und `JoyB0` bis `JoyB4`, die IEC-Punkte und `nReset`. Ich kopiere die Tafel nicht in dieses Archiv, sondern verlinke auf das Wiki.

<!-- TODO: Bestätigen, dass die Tafel das Wiki-Bild C64DTV_solderpoints.jpg ist. Welche Seite zeigt die Belegung des Datenkabels für Joystick-Port 2? Die Links stammen vom Autor und sind nicht geprüft (web.archive.org war von hier aus nicht abrufbar). -->

---

## Gallery / Galerie

### Photos / Fotos

<!-- TODO: Fotos (reicht der Autor nach): der PAL-DTV2 mit dem Anschluss für Joystick-Port 2, das Datenkabel, der Testaufbau mit "WAITING..." auf dem Fernseher, ggf. das Gerät vor der Restaurierung. Ablage in images/, Bildunterschrift mit Was und Jahr. -->

### Screenshots

<!-- TODO (optional): Screenshot aus VICE mit dem Test eines Images, ggf. mit dem DTVSlimtro-Menü. -->

---

## Downloads

| File / Datei | Version | Date / Datum | Source / Quelle |
|---|---|---|---|
| `rescue_bin.lha` (21 kB) | – | 2013-04 | A1K forum, attachment of the guide / A1K-Forum, Anhang der Anleitung |

<!-- TODO: Rescue-Image (frei verwendbar) ins Archiv legen und verlinken. Der Forenanhang ist ggf. nicht mehr abrufbar, das ist nicht geprüft. Links und Downloads liefert der Autor nach. Aktuelle Bezugsquellen für DTVTrans, DTVTrans Plus, DTVSlimtro, DTVFSEdit, directio_fixed und VICE ergänzen. Das Custom-ROM kommt nicht ins Archiv. -->

---

## References / Quellen

- a1k.org forum, Hardware section, thread "DTV64 flashen für Anfänger", started by me on 2013-04-13 (15 posts, all on that day): <https://www.a1k.org/forum/index.php?threads/37521/> / a1k.org-Forum, Bereich Hardware, Thread „DTV64 flashen für Anfänger“, von mir begonnen am 2013-04-13 (15 Beiträge, alle an diesem Tag)
- a1k.org forum, Amiga & Retro Events, thread "powerless #4 @ otr & itg", started by me on 2012-06-22, with my post of 2026-10-29 about the evening of the first flash: <https://www.a1k.org/forum/index.php?threads/32621/> / a1k.org-Forum, Bereich Amiga & Retro Events, Thread „powerless #4 @ otr & itg“, von mir begonnen am 2012-06-22, mit meinem Beitrag vom 2026-10-29 zum Abend des ersten Flashens
- C64 DTV Hacking Wiki, named in the guide as the main source for tools, download links and the cable pinout; archived copies at the Internet Archive: [main page](https://web.archive.org/web/20071011034024/http://picobay.com/dtv_wiki/index.php?title=C64_DTV_Hacking_Wiki), [DTV Mods](https://web.archive.org/web/20071213181141/http://picobay.com/dtv_wiki/index.php?title=DTV_Mods), [DTV Utilities](https://web.archive.org/web/20071213191920/http://picobay.com/dtv_wiki/index.php?title=DTV_Utilities), [solder points](https://web.archive.org/web/20110207104858/http://picobay.com/dtv_wiki/index.php?title=Image:C64DTV_solderpoints.jpg) / C64 DTV Hacking Wiki, in der Anleitung als wichtigste Anlaufstelle für Werkzeuge, Download-Links und Kabelbelegung genannt; archivierte Kopien im Internet Archive: Hauptseite, DTV Mods, DTV Utilities, Lötpunkte

<!-- TODO: Links nicht geprüft (a1k.org lässt automatisierte Zugriffe nicht zu, die Texte wurden vom Autor als gespeicherte Seiten bereitgestellt; web.archive.org war von hier aus nicht abrufbar, die Wayback-Links stammen vom Autor). -->

---

## Notes / Hinweise

**EN:** Many thanks to A1200ERC for the hardware donation. Ideas and remarks from the thread, paraphrased: CrazyIcecap pointed to the SD2IEC with TULF as a less risky route and showed his own, fully expanded DTV in his showroom. boing4000 (R.I.P.) expanded his PAL DTV with a PS/2 keyboard, an IEC port and joystick sockets and decided not to flash it because of the risk. GottKohl reported a DTV that died while soldering. PeterLustig named the Chameleon as the "really true" expansion.

**DE:** Vielen Dank an A1200ERC für die Hardwarespende. Ideen und Hinweise aus dem Thread, sinngemäß wiedergegeben: CrazyIcecap verwies auf das SD2IEC mit TULF als weniger riskanten Weg und zeigte seinen eigenen, voll ausgebauten DTV in seinem Showroom. boing4000 (R.I.P.) hat seinen PAL-DTV mit PS/2-Tastatur, IEC-Port und Joystick-Buchsen ausgebaut und wegen des Risikos auf das Flashen verzichtet. GottKohl berichtete von einem DTV, der beim Löten kaputtgegangen ist. PeterLustig nannte den Chameleon als die „wirklich wahre“ Erweiterung.

<!-- TODO: Dankesliste bestätigen. -->

---

<sub>Project page last updated / Seite zuletzt aktualisiert: 2026-12-16</sub>
