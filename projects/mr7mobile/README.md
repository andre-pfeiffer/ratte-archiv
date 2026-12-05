# Macrium Reflect / Rescue media with USB stick and SD card backup for Macrium Reflect 7

> **EN:** A step-by-step guide that adds backup support for removable drives (USB sticks, SD cards) to the rescue medium of Macrium Reflect 7. It is based on Windows 11 PE (x64) and the signed `diskmod` driver. Published on the reboot.pro forum in early 2022.
>
> **DE:** Eine Schritt-für-Schritt-Anleitung, die das Rettungsmedium von Macrium Reflect 7 um die Sicherung von Wechseldatenträgern (USB-Sticks, SD-Karten) erweitert. Sie basiert auf Windows 11 PE (x64) und dem signierten Treiber `diskmod`. Anfang 2022 im Forum reboot.pro veröffentlicht.

## Release Information / Eckdaten

| | |
|---|---|
| **Project start / Projektbeginn** | 2022-01 |
| **First release / Erste Veröffentlichung** | early 2022 / Anfang 2022 |
| **Latest version / Aktuelle Version** | *zu ergänzen / to be added* (guide for Macrium Reflect 7.3.6391 and diskmod 0.0.2.2) |
| **Platform / Plattform** | PC, Windows 11 x64 (build 22000.348 or newer; in theory Windows 10 works too / ab Build 22000.348; theoretisch geht auch Windows 10) |
| **Type / Art** | Anleitung / Guide |
| **Status** | Abgeschlossen / Completed |
| **Distribution / Verbreitung** | reboot.pro forum, Tutorials section (forum now offline) / Bereich Tutorials (Forum inzwischen offline) |
| **License / Lizenz** | Guide / Anleitung: freely usable / frei verwendbar; `diskmod` driver / Treiber: free to use / zur freien Verwendung |
| **Related projects / Verwandte Projekte** | None; only a loose link to the Windows world / Keine; nur ein loser Bezug zur Windows-Welt |


---

## English

### Overview

Macrium Reflect 7 normally backs up local drives only. Removable media such as USB sticks or SD cards are not offered as backup sources. This project is my step-by-step guide that changes that. It adds the signed `diskmod` driver (version 0.0.2.2) to the rescue medium that Macrium Reflect 7 creates, which is based on Windows 11 PE (x64). When the PC is booted from this medium, the USB sticks and SD cards are treated like internal drives and can be backed up.

I use it to make archives of setup sticks and of Raspberry Pi SD cards. The guide is written for Macrium Reflect 7.3.6391, the last version 7.

### Why it was made

Macrium Reflect 7 is my favourite backup program for the PC. I do not like the newer version 8, so I wanted to stay with 7.3.6391. The question was: can I keep using this version and still back up removable media with it? The goal was to be able to create archives of setup sticks and Raspberry Pi SD cards.

This is neither a new program nor a patch of Macrium Reflect itself. Reflect stays as it is; only the rescue medium that it creates is extended. The idea, the method and the guide are my own work. The tools it uses (Macrium Reflect, the `diskmod` driver, DismGUI, TakeOwnershipEx) come from others, see Notes.

### Background

Macrium Reflect 7 sees only local drives. A USB stick or an SD card therefore cannot be selected as the source of a backup. This is a problem if you want to keep a copy of a setup stick, a Windows To Go stick or the SD card of a Raspberry Pi. The tutorial also points out that the same method gives an improved Windows 7 To Go drive, because with `diskmod` the USB drive is treated like an internal drive.

### Project History

In early 2022 I published the guide in the Tutorials section of the reboot.pro forum. It describes how to extend an existing Macrium Reflect 7 rescue medium for Windows 11 PE x64 (build 22000.348) with the signed `diskmod` driver 0.0.2.2. The `diskmod` driver and its signed version had been made for me a long time earlier by a forum user (see Notes).

I got no feedback on the guide, and there were no later versions. I use the extended rescue medium in my daily work, without problems. The reboot.pro forum is offline today, so this archive now keeps the guide.

<!-- TODO: Optional: erste Versuche und Tests vor der Veröffentlichung (die Dateidaten der Screenshots liegen im November 2021). -->

### Technical Description

The rescue medium of Macrium Reflect 7 is a Windows PE image. Its central file is `boot.wim` in the directory `sources`. The guide opens a copy of this file, adds the driver, completes the integration by hand, and writes the file back to the rescue medium.

1. **Mounting the image.** The `boot.wim` is copied to `C:\dismdir`, and a subdirectory `tmp` is created. With DismGUI the image is mounted into this directory.
2. **Adding the driver.** The unpacked driver archive is added with the DismGUI function "Driver Management" (options "Force Unsigned" and "Recurse").
3. **Manual completion.** Because of the way the driver archive is built, some steps remain. With TakeOwnershipEx the new `diskmod` directory in the driver store of the image (`windows\system32\driverstore\filerepository`) is unlocked. The files `diskmo64.sys`, `diskmod.cat` and `diskmod.sys` are copied into it from the driver archive, and the original access rights are restored afterwards. Then `diskmo64.sys` is copied to `windows\system32\drivers` and renamed to `diskmod.sys`.
4. **Registry.** In RegEdit the registry files `SOFTWARE` and `SYSTEM` from `windows\system32\config` of the mounted image are loaded under `HKEY_LOCAL_MACHINE` as `PE_SOFTWARE` and `PE_SYSTEM`. The file `sig_diskmod_2_wpe.reg` then makes the necessary entries for the driver. Afterwards the two structures are unloaded again.
5. **Writing back.** The image is dismounted with DismGUI, the changes are committed, and the modified `boot.wim` replaces the old file on the rescue medium.

<!-- TODO: Prüfen, ob die Beschreibung des Prinzips (Treiber lässt Wechseldatenträger als lokale Laufwerke erscheinen) so stimmt und ob du etwas zur Funktionsweise von diskmod ergänzen willst. -->

### Features

- Backup of USB sticks and SD cards with Macrium Reflect 7 from the rescue medium
- Works with the signed `diskmod` driver 0.0.2.2
- The rescue medium itself (the USB stick it boots from) becomes visible in the drive selection
- Optional: preset for the default backup folder of Macrium Reflect (`reflect_preset.reg`)
- Also suitable for upgrading Windows 7 To Go drives

### Requirements

- A current Windows 11 x64 (build 22000.348 or newer; in theory Windows 10 works too)
- Macrium Reflect 7 (version 7.3.6391) and a rescue medium created with it; the Free Edition is sufficient
- The signed driver `diskmod` 0.0.2.2
- DismGUI and TakeOwnershipEx
- The same file paths as in the guide (`C:\dismdir` and its subdirectories), otherwise the guide does not work

### Installation and Usage

Short version of the guide. The full tutorial with screenshots is on reboot.pro (see References).

1. Create a rescue medium with Macrium Reflect 7 and take `boot.wim` from its directory `sources`.
2. Create `C:\dismdir`, copy `boot.wim` into it, and create the subdirectory `tmp`.
3. Start DismGUI as administrator, select the WIM file and the mount location, and mount the image.
4. Unpack the signed driver archive into `C:\dismdir`. In "Driver Management" select it, activate "Force Unsigned" and "Recurse", and click "Add Drivers".
5. In "Mount Control" click "Open Mounted Folder". Unlock the new `diskmod` directory in the driver store with TakeOwnershipEx, copy `diskmo64.sys`, `diskmod.cat` and `diskmod.sys` into it, and restore the access rights.
6. Copy `diskmo64.sys` to `windows\system32\drivers` and rename it to `diskmod.sys`.
7. In RegEdit load `SOFTWARE` as `PE_SOFTWARE` and `SYSTEM` as `PE_SYSTEM`.
8. Optional: to change the default backup folder, also load `DEFAULT` as `PE_DEFAULT`, run `reflect_preset.reg`, and change the entry `Folder` to the wanted directory.
9. Run `sig_diskmod_2_wpe.reg`.
10. Unload the `PE_` structures and close RegEdit.
11. In DismGUI choose "Dismount WIM" and commit the changes.
12. Copy the modified `boot.wim` back to the rescue medium, replacing the old file.

Then boot the rescue medium. The USB stick you booted from should now appear in the drive selection. Other USB sticks and SD cards appear after a refresh of the drive list and can be backed up.

<!-- TODO: Den Pfad der Registry-Einstellung für den Sicherungsordner prüfen (auf dem Screenshot: PE_DEFAULT\Software\Macrium\Reflect\Recent Folders\Image\0, Eintrag "Folder"). -->

### Known Limitations

- The guide only works if the file names and paths are identical to those in the guide.
- It describes Macrium Reflect 7.3.6391, Windows 11 build 22000.348 and `diskmod` 0.0.2.2. Macrium Reflect 8 is not covered.
- Several steps have to be done by hand because of the way the driver archive is built.

### Version History

| Version | Date | Notes |
|---------|------|-------|
| Guide for Macrium Reflect 7.3.6391 / diskmod 0.0.2.2 | early 2022 | Tutorial published on reboot.pro; no later versions |

---

## Deutsch

### Übersicht

Macrium Reflect 7 sichert normalerweise nur lokale Datenträger. Wechseldatenträger wie USB-Sticks oder SD-Karten werden nicht als Sicherungsquelle angeboten. Dieses Projekt ist meine Schritt-für-Schritt-Anleitung, die das ändert. Sie fügt dem Rettungsmedium, das Macrium Reflect 7 erstellt und das auf Windows 11 PE (x64) basiert, den signierten Treiber `diskmod` (Version 0.0.2.2) hinzu. Wenn der PC von diesem Medium gestartet wird, werden die USB-Sticks und SD-Karten wie interne Laufwerke behandelt und lassen sich sichern.

Ich nutze es, um Archive von Setup-Sticks und von SD-Karten für den Raspberry Pi anzulegen. Die Anleitung ist für Macrium Reflect 7.3.6391 geschrieben, die letzte Version 7.

### Warum es entstand

Macrium Reflect 7 ist mein Lieblingsprogramm für die Datensicherung am PC. Die neuere Version 8 mag ich irgendwie nicht, deshalb wollte ich bei 7.3.6391 bleiben. Die Frage war: Kann ich diese Version weiter nutzen und trotzdem Wechseldatenträger damit sichern? Das Ziel war, Archive von Setup-Sticks und Raspberry-Pi-SD-Karten anlegen zu können.

Es ist weder ein neues Programm noch ein Patch von Macrium Reflect selbst. Reflect bleibt, wie es ist; erweitert wird nur das Rettungsmedium, das es erstellt. Die Idee, das Verfahren und die Anleitung stammen von mir. Die verwendeten Werkzeuge (Macrium Reflect, der Treiber `diskmod`, DismGUI, TakeOwnershipEx) stammen von anderen, siehe Hinweise.

### Hintergrund

Macrium Reflect 7 sieht nur lokale Laufwerke. Ein USB-Stick oder eine SD-Karte lässt sich deshalb nicht als Quelle einer Sicherung auswählen. Das ist ein Problem, wenn man eine Kopie eines Setup-Sticks, eines Windows-To-Go-Sticks oder der SD-Karte eines Raspberry Pi behalten möchte. Die Anleitung weist außerdem darauf hin, dass sich mit demselben Verfahren ein verbessertes Windows-7-To-Go-Laufwerk herstellen lässt, weil das USB-Laufwerk mit `diskmod` wie ein internes Laufwerk behandelt wird.

### Projektgeschichte

Anfang 2022 habe ich die Anleitung im Bereich Tutorials des Forums reboot.pro veröffentlicht. Sie beschreibt, wie man ein vorhandenes Macrium-Reflect-7-Rettungsmedium für Windows 11 PE x64 (Build 22000.348) um den signierten Treiber `diskmod` 0.0.2.2 erweitert. Der Treiber `diskmod` und seine signierte Fassung waren mir lange vorher von einem Forennutzer angefertigt worden (siehe Hinweise).

Rückmeldungen zur Anleitung gab es keine, und spätere Versionen auch nicht. Ich setze das erweiterte Rettungsmedium täglich ein, ohne Probleme. Das Forum reboot.pro ist heute offline, deshalb bewahrt dieses Archiv die Anleitung.

<!-- TODO: Optional: erste Versuche und Tests vor der Veröffentlichung (die Dateidaten der Screenshots liegen im November 2021). -->

### Technische Beschreibung

Das Rettungsmedium von Macrium Reflect 7 ist ein Windows-PE-Abbild. Seine zentrale Datei ist `boot.wim` im Verzeichnis `sources`. Die Anleitung öffnet eine Kopie dieser Datei, fügt den Treiber hinzu, schließt die Einbindung von Hand ab und schreibt die Datei zurück auf das Rettungsmedium.

1. **Das Abbild einbinden.** Die `boot.wim` wird nach `C:\dismdir` kopiert, und es wird ein Unterverzeichnis `tmp` angelegt. Mit DismGUI wird das Abbild in dieses Verzeichnis eingebunden.
2. **Den Treiber hinzufügen.** Das entpackte Treiberarchiv wird mit der DismGUI-Funktion „Driver Management“ hinzugefügt (Optionen „Force Unsigned“ und „Recurse“).
3. **Manuelle Nacharbeit.** Wegen des Aufbaus des Treiberarchivs bleiben einige Schritte übrig. Mit TakeOwnershipEx wird das neue Verzeichnis `diskmod` im Treiberspeicher des Abbilds (`windows\system32\driverstore\filerepository`) freigegeben. Die Dateien `diskmo64.sys`, `diskmod.cat` und `diskmod.sys` werden aus dem Treiberarchiv hineinkopiert, danach werden die ursprünglichen Zugriffsrechte wiederhergestellt. Dann wird `diskmo64.sys` nach `windows\system32\drivers` kopiert und in `diskmod.sys` umbenannt.
4. **Registry.** In RegEdit werden die Registrierungsdateien `SOFTWARE` und `SYSTEM` aus `windows\system32\config` des eingebundenen Abbilds unter `HKEY_LOCAL_MACHINE` als `PE_SOFTWARE` und `PE_SYSTEM` geladen. Die Datei `sig_diskmod_2_wpe.reg` macht dann die nötigen Einträge für den Treiber. Danach werden die beiden Strukturen wieder entfernt.
5. **Zurückschreiben.** Das Abbild wird mit DismGUI getrennt, die Änderungen werden übernommen, und die geänderte `boot.wim` ersetzt die alte Datei auf dem Rettungsmedium.

<!-- TODO: Prüfen, ob die Beschreibung des Prinzips (Treiber lässt Wechseldatenträger als lokale Laufwerke erscheinen) so stimmt und ob du etwas zur Funktionsweise von diskmod ergänzen willst. -->

### Funktionen

- Sicherung von USB-Sticks und SD-Karten mit Macrium Reflect 7 vom Rettungsmedium aus
- Funktioniert mit dem signierten Treiber `diskmod` 0.0.2.2
- Das Rettungsmedium selbst (der USB-Stick, von dem gestartet wird) erscheint in der Laufwerksauswahl
- Optional: Voreinstellung für den Standard-Sicherungsordner von Macrium Reflect (`reflect_preset.reg`)
- Auch geeignet, um Windows-7-To-Go-Laufwerke zu verbessern

### Voraussetzungen

- Ein aktuelles Windows 11 x64 (ab Build 22000.348; theoretisch geht auch Windows 10)
- Macrium Reflect 7 (Version 7.3.6391) und ein damit erstelltes Rettungsmedium; die Free Edition reicht aus
- Der signierte Treiber `diskmod` 0.0.2.2
- DismGUI und TakeOwnershipEx
- Dieselben Dateipfade wie in der Anleitung (`C:\dismdir` und seine Unterverzeichnisse), sonst funktioniert die Anleitung nicht

### Installation und Verwendung

Kurzfassung der Anleitung. Das vollständige Tutorial mit Screenshots steht auf reboot.pro (siehe Quellen).

1. Mit Macrium Reflect 7 ein Rettungsmedium erstellen und die `boot.wim` aus dessen Verzeichnis `sources` nehmen.
2. `C:\dismdir` anlegen, `boot.wim` hineinkopieren und das Unterverzeichnis `tmp` erstellen.
3. DismGUI als Administrator starten, die WIM-Datei und den Einbindungsort wählen und das Abbild einbinden.
4. Das signierte Treiberarchiv nach `C:\dismdir` entpacken. Unter „Driver Management“ auswählen, „Force Unsigned“ und „Recurse“ aktivieren und „Add Drivers“ anklicken.
5. Unter „Mount Control“ auf „Open Mounted Folder“ klicken. Das neue `diskmod`-Verzeichnis im Treiberspeicher mit TakeOwnershipEx freigeben, `diskmo64.sys`, `diskmod.cat` und `diskmod.sys` hineinkopieren und die Zugriffsrechte wiederherstellen.
6. `diskmo64.sys` nach `windows\system32\drivers` kopieren und in `diskmod.sys` umbenennen.
7. In RegEdit `SOFTWARE` als `PE_SOFTWARE` und `SYSTEM` als `PE_SYSTEM` laden.
8. Optional: Um den Standard-Sicherungsordner zu ändern, zusätzlich `DEFAULT` als `PE_DEFAULT` laden, `reflect_preset.reg` ausführen und den Eintrag `Folder` auf das gewünschte Verzeichnis ändern.
9. `sig_diskmod_2_wpe.reg` ausführen.
10. Die `PE_`-Strukturen entfernen und RegEdit schließen.
11. In DismGUI „Dismount WIM“ wählen und die Änderungen übernehmen.
12. Die geänderte `boot.wim` auf das Rettungsmedium zurückkopieren und die alte Datei ersetzen.

Anschließend das Rettungsmedium starten. Der USB-Stick, von dem gestartet wurde, sollte jetzt in der Laufwerksauswahl erscheinen. Weitere USB-Sticks und SD-Karten erscheinen nach einer Aktualisierung der Laufwerksliste und lassen sich sichern.

<!-- TODO: Den Pfad der Registry-Einstellung für den Sicherungsordner prüfen (auf dem Screenshot: PE_DEFAULT\Software\Macrium\Reflect\Recent Folders\Image\0, Eintrag "Folder"). -->

### Bekannte Einschränkungen

- Die Anleitung funktioniert nur, wenn Dateinamen und Pfade mit denen der Anleitung übereinstimmen.
- Sie beschreibt Macrium Reflect 7.3.6391, Windows 11 Build 22000.348 und `diskmod` 0.0.2.2. Macrium Reflect 8 ist nicht abgedeckt.
- Mehrere Schritte müssen wegen des Aufbaus des Treiberarchivs von Hand erledigt werden.

### Versionsgeschichte

| Version | Datum | Beschreibung |
|---------|-------|--------------|
| Anleitung für Macrium Reflect 7.3.6391 / diskmod 0.0.2.2 | Anfang 2022 | Tutorial auf reboot.pro veröffentlicht; keine späteren Versionen |

---

## Gallery / Galerie

### Screenshots

<!-- TODO: Bilder in images/ ablegen, jeweils mit Bildunterschrift (Was, Jahr). Gedacht sind: Macrium Reflect 7.3.6391 mit Info-Fenster und Windows 11 (Build 22000.348); DismGUI mit eingebundener boot.wim; Treiberordner mit den drei kopierten Dateien; RegEdit mit PE_SOFTWARE und PE_SYSTEM; Laufwerksauswahl im Rettungsmedium mit USB-Stick und SD-Karte. -->

### Photos / Fotos

<!-- TODO: Falls vorhanden: Fotos von gesicherten Setup-Sticks oder Raspberry-Pi-SD-Karten, vom Rettungsstick. -->

---

## Downloads

| File / Datei | Version | Date / Datum | Source / Quelle |
|---|---|---|---|
| Archive with `sig_diskmod_2_wpe.reg`, `reflect_preset.reg` and the signed driver / Archiv mit `sig_diskmod_2_wpe.reg`, `reflect_preset.reg` und dem signierten Treiber (*to be added / wird ergänzt*) | *zu ergänzen / to be added* | early 2022 / Anfang 2022 | Originally on reboot.pro (now offline) / Ursprünglich auf reboot.pro (inzwischen offline) |

**EN:** The original download on reboot.pro contained everything except Macrium Reflect itself, which is protected. Instead, the guide linked to the manufacturer. The archive will be added to this page later.

**DE:** Der ursprüngliche Download auf reboot.pro enthielt alles außer Macrium Reflect selbst, das geschützt ist. Stattdessen verwies die Anleitung per Link auf den Hersteller. Das Archiv wird später auf dieser Seite ergänzt.

<!-- TODO: Archiv hochladen; Dateiliste, Versionsstand und Datum eintragen (Ordner "sig_diskm.0.0.2.2" laut Screenshot). -->
<!-- TODO: Download-Links der Werkzeuge DismGUI und TakeOwnershipEx, falls sie hier aufgeführt werden sollen. -->

---

## References / Quellen

- reboot.pro forum, Tutorials: HowTo "Recovery media for hard disks and removable media with Macrium Reflect 7.3.6391 based on Windows11 Build 22000.348 and signed DiskMod 0.0.2.2", early 2022 / Anfang 2022 (author / Autor: André "Ratte" Pfeiffer). The forum is now offline, so no link is available / Das Forum ist inzwischen offline, ein Link ist daher nicht verfügbar.
- Macrium Reflect, Paramount Software UK Ltd.: <https://www.macrium.com> (link not checked / Link nicht geprüft)

---

## Notes / Hinweise

**EN:** The idea, the implementation and the guide are my own work. The tools come from others. Macrium Reflect is a product of Paramount Software UK Ltd. The `diskmod` driver and its signed version were made for me a long time ago by a forum user and released for free use. His name is either in the driver archive or no longer known to me. DismGUI and TakeOwnershipEx are not my work either; their authors are not known to me, but they are credited in the tools themselves. As always, no liability: the guide changes system files and registry entries of a rescue image, so everyone does this at their own risk.

**DE:** Die Idee, die Umsetzung und die Anleitung stammen von mir. Die Werkzeuge stammen von anderen. Macrium Reflect ist ein Produkt von Paramount Software UK Ltd. Der Treiber `diskmod` und seine signierte Fassung wurden mir vor langer Zeit von einem Forennutzer angefertigt und zur freien Verwendung überlassen. Sein Name steht entweder im Treiberarchiv oder ist mir nicht mehr bekannt. Auch DismGUI und TakeOwnershipEx stammen nicht von mir; ihre Urheber sind mir nicht bekannt, sie sind aber in den Werkzeugen selbst vermerkt. Wie immer keine Haftung: Die Anleitung ändert Systemdateien und Registry-Einträge eines Rettungsabbilds, jeder macht das auf eigene Gefahr.

<!-- TODO: Name des diskmod-Entwicklers, falls er im Treiberarchiv steht (beim Hochladen des Archivs prüfen). -->

---

<sub>Project page last updated / Seite zuletzt aktualisiert: 2026-12-05</sub>

## References / Quellen

Additional information, links and acknowledgements.

https://web.archive.org/web/20220120110421/http://reboot.pro/
