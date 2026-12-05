# Windows Xtreme Compact / Highly optimised compact Windows installation

> **EN:** Windows Xtreme Compact is a step-by-step guide for installing Windows 10 or 11 with compressed system files, to get by with as little disk space as possible. In the video example the used space drops from 10.0 GB to 6.40 GB.
>
> **DE:** Windows Xtreme Compact ist eine Schritt-für-Schritt-Anleitung, um Windows 10 oder 11 mit komprimierten Systemdateien zu installieren und mit möglichst wenig Speicherplatz auszukommen. Im Beispiel des Videos sinkt der belegte Platz von 10,0 GB auf 6,40 GB.

## Release Information / Eckdaten

| | |
|---|---|
| **Project start / Projektbeginn** | 2016-02 |
| **First release / Erste Veröffentlichung** | 2016-02-15 (video / Video) |
| **Latest version / Aktuelle Version** | 2016-02-15 (single release, no later versions / einzige Fassung, keine weiteren) |
| **Platform / Plattform** | Windows 10 and 11, Home and Pro / Windows 10 und 11, Home und Pro (the video shows Windows 10 Home x64, build 10586 / das Video zeigt Windows 10 Home x64, Build 10586) |
| **Type / Art** | Anleitung / Guide (with video / mit Video) |
| **Status** | Abgeschlossen / Completed |
| **Distribution / Verbreitung** | YouTube, channel / Kanal computerhobby |
| **License / Lizenz** | Freely distributable / Frei weitergebbar |
| **Related projects / Verwandte Projekte** | none / keine |

---

## English

### Overview

Windows Xtreme Compact is a step-by-step guide for installing Windows so that the system files take up as little disk space as possible. The guide works with Windows 10 and 11, Home and Pro. The target disk is prepared by hand with `diskpart`, Windows Setup is started from the install media with `setup /noreboot /compact`, and the freshly copied system is compressed with `compact` before the first start. After the first start, a disk cleanup, a backup and a second compression run follow.

In the example of the video (Windows 10 Home x64), the used space on the system partition drops from 10.0 GB (standard installation, uncompressed) to 6.40 GB. That is a saving of 3.60 GB, or 36 percent. According to the video, the extra work takes about four hours. The sizes differ with other Windows versions; newer versions are usually larger than their predecessors.

### Why it was made

I wanted to keep my Acer Aspire E11 usable. Its 32 GB eMMC drive is permanently installed, so more space was not an option, and the question was how small a complete Windows installation can be kept so that updates still fit. The guide is the essence of my efforts to answer this. Beforehand I had tried several variants for keeping Windows small, such as WIMBoot, Compact OS alone and drive compression, without documenting them. I recorded only the best version, and that is Xtreme Compact. The procedure, the individual steps and the video are entirely my own work; I did not follow a template.

### Background

The Acer Aspire E11 was delivered with Windows 8.1 with Bing. Its 32 GB eMMC drive is permanently installed. Over time it became harder and harder to install updates with so little space.

### Project History

I started the project in February 2016. The device was an Acer Aspire E11 with a permanently installed 32 GB eMMC drive. I worked out the guide, the steps and the video myself. To record the video I used a virtual PC whose drive had the same size as the eMMC drive of my Acer Aspire E11; the 29 GB disk in the video is this virtual drive. I could record the virtual PC with built-in tools and turn the recording into the video. I published it on 15 February 2016 on my YouTube channel computerhobby, under the title "Windows10 home x64 Xtreme Compact Installation" (see References). It is the only version of the guide; there were no later ones.

### Technical Description

The guide combines three measures. All of them use only tools from the Windows setup media and from Windows itself (`diskpart`, `setup`, `compact`, `cleanmgr`).

1. **Compressed volume from the start.** The system partition is formatted with `format fs=ntfs label="Win10" quick compress`, so NTFS compression is already switched on for the volume when Windows is copied to it. On the finished system, the option "Compress this drive to save disk space" is ticked.
2. **Compression of the copied system before the first start.** Setup is started with `/noreboot`, so it does not restart after copying the files. From the command prompt of the setup media, `compact` is run on the system partition, which has the drive letter `W:` at this point. A first run compresses the files; a second, forced run additionally uses LZX compression for executable files.
3. **Cleanup and another run on the installed system.** After the first start, Disk Cleanup (`cleanmgr`) removes temporary files and old restore points. Then `compact` with LZX is run again, now on `C:`.

During the early phase the computer stays off the network. Otherwise updates would fill the disk before the system is set up, cleaned and backed up.

#### Partition layout used in the video

| Partition | Size | File system | Created with |
|---|---|---|---|
| EFI (system) | 100 MB | FAT32 | `create partition efi size=100 offset=1024`, `format fs=fat32 quick` |
| MSR (reserved) | 128 MB | none, not formatted | `create partition msr size=128` |
| Windows (primary) | rest of the disk, 28.8 GB in the video | NTFS, label `Win10`, compressed | `create partition primary`, `format fs=ntfs label="Win10" quick compress` |

The disk is converted to GPT with `convert gpt`, so the guide is written for booting in EFI mode.

#### The compact commands

| Option | Meaning |
|---|---|
| `/c` | compress the files |
| `/s:"w:"` | work on the given drive including all subdirectories |
| `/i` | continue even if errors occur |
| `/f` | force compression, also of files that are already compressed |
| `/q` | report only the essential information |
| `/exe:lzx` | use LZX compression for executable files |

#### Values shown in the video

All sizes are as shown by Windows, in binary gigabytes (1 GB = 1,073,741,824 bytes). They apply to Windows 10 Home x64, build 10586.

| Step | Result |
|---|---|
| Standard installation, uncompressed | 10,755,219,456 bytes used (10.0 GB) of 28.7 GB |
| After the procedure | 6,881,525,760 bytes used (6.40 GB), 36 percent less |
| First `compact` run on `W:` | 75,494 files in 20,057 directories; 911,807,422 bytes stored as 838,759,370 bytes; ratio 1.1 to 1 |
| Second `compact` run on `W:` with `/f /exe:lzx` | 99,446 files in 20,056 directories; 13,960,351,036 bytes stored as 6,517,079,771 bytes; ratio 2.1 to 1 |

The 13.96 billion bytes before the second run are more than the 10.0 GB of the finished standard installation, because at this point Windows still holds temporary files in the background.

### Features

- Saves about 3.6 GB (36 percent) on the system partition in the video example
- Compresses the whole system partition, executables with LZX
- Works from the Windows setup media with built-in tools only
- Keeps updates away until the system is set up, cleaned and backed up
- Leaves a backup that can serve as the starting point for any later reinstallation
- Works with Windows 10 and 11, Home and Pro

### Requirements

- Windows 10 or 11 install media (Home or Pro) on a USB stick; the video uses Windows 10 Home x64, build 10586, with the German setup
- A computer that boots in EFI mode, because the guide converts the disk to GPT
- A target disk whose contents may be erased
- About four hours of extra time, according to the video

### Installation and Usage

**Warning:** The command `clean` deletes all partitions on the selected disk. Everything on it is lost. Check the disk number with `list disk` before you continue.

1. Remove network cables if present, and do not connect to a WLAN until the end. This keeps updates from flooding the disk before the system is set up and cleaned. Boot from the USB stick.
2. Open a command prompt with `Shift+F10`.
3. Prepare the disk. In the video it is disk 0; adjust the number to your system:

```
diskpart
list disk
select disk 0
clean
convert gpt
create partition efi size=100 offset=1024
format fs=fat32 quick
create partition msr size=128
create partition primary
format fs=ntfs label="Win10" quick compress
assign letter=w
exit
```

4. Start the installation from the same prompt:

```
setup /noreboot /compact
```

5. In the Setup window, choose the language and "Next", then the custom installation (install Windows only). On the partition page, select the large `Win10` partition and click only "Next".
6. When Setup reports that it will continue after the restart, close this message. The PC does not restart yet because of `/noreboot`.
7. In the command prompt, compress the system partition in two runs:

```
compact /c /s:"w:" /i /q
compact /c /s:"w:" /i /f /q /exe:lzx
```

8. Close the prompt with `exit` and close the Setup window (confirm with "Yes"). The PC restarts and prepares the devices.
9. In the first-run setup, do not connect to a WLAN.
10. After reaching the desktop, open a command prompt as administrator (right-click on the Start button, then "Command Prompt (Admin)", confirm the User Account Control).
11. Start `cleanmgr`. Select the files to delete, then on the "More Options" tab delete all restore points except the latest.
12. Compress again, now on the installed system:

```
compact /c /s:"c:" /i /f /exe:lzx
```

13. Done. Now is the time for a backup. It can serve as the starting point if a reinstallation is ever needed.

### Known Limitations

- The sizes before and after differ with other Windows versions; newer versions are usually larger than their predecessors.
- The video shows one system only: Windows 10 Home x64, build 10586, German setup.
- The guide erases the target disk completely and uses a GPT disk with EFI boot.

### Version History

| Version | Date | Notes |
|---------|------|-------|
| single release / einzige Fassung | 2016-02-15 | Video guide for Windows 10 Home x64, build 10586; no later versions |

---

## Deutsch

### Übersicht

Windows Xtreme Compact ist eine Schritt-für-Schritt-Anleitung, um Windows so zu installieren, dass die Systemdateien möglichst wenig Platz belegen. Die Anleitung funktioniert mit Windows 10 und 11, Home und Pro. Die Zielfestplatte wird von Hand mit `diskpart` eingerichtet, das Windows-Setup wird vom Installationsmedium mit `setup /noreboot /compact` gestartet, und das frisch kopierte System wird vor dem ersten Start mit `compact` komprimiert. Nach dem ersten Start folgen eine Datenträgerbereinigung, ein Backup und ein zweiter Komprimierungslauf.

Im Beispiel des Videos (Windows 10 Home x64) sinkt der belegte Platz auf der Systempartition von 10,0 GB (Standardinstallation, unkomprimiert) auf 6,40 GB. Das sind 3,60 GB oder 36 Prozent weniger. Der Mehraufwand beträgt laut Video etwa vier Stunden. Bei anderen Windows-Versionen weichen die Größen ab; neuere Versionen sind in der Regel größer als ihre Vorgänger.

### Warum es entstand

Ich wollte mein Acer Aspire E11 brauchbar halten. Sein 32-GB-eMMC-Laufwerk ist fest verbaut, mehr Platz gab es also nicht, und die Frage war, wie klein sich eine vollständige Windows-Installation halten lässt, damit Updates noch hineinpassen. Die Anleitung ist die Essenz meiner Bemühungen, darauf eine Antwort zu finden. Im Vorfeld hatte ich verschiedene Varianten ausprobiert, Windows klein zu halten, zum Beispiel WIMBoot, nur Compact OS und die Laufwerkskomprimierung, ohne sie zu dokumentieren. Festgehalten habe ich nur die beste Version, und das ist Xtreme Compact. Das Vorgehen, die einzelnen Schritte und das Video habe ich komplett selbst erarbeitet; es gab keine Vorlage.

### Hintergrund

Das Acer Aspire E11 wurde werksseitig mit Windows 8.1 with Bing ausgeliefert. Sein 32-GB-eMMC-Laufwerk ist fest verbaut. Mit der Zeit wurde es mit so wenig Platz immer schwieriger, Updates zu installieren.

### Projektgeschichte

Das Projekt habe ich im Februar 2016 begonnen. Das Gerät war ein Acer Aspire E11 mit fest verbautem 32-GB-eMMC-Laufwerk. Die Anleitung, die Schritte und das Video habe ich selbst erarbeitet. Zum Aufnehmen des Videos habe ich einen virtuellen PC verwendet, dessen Laufwerk dieselbe Größe hatte wie das eMMC-Laufwerk meines Acer Aspire E11; der Datenträger mit 29 GB im Video ist dieses virtuelle Laufwerk. Den virtuellen PC konnte ich mit Bordmitteln aufzeichnen und die Aufnahme zum Video weiterverarbeiten. Am 15. Februar 2016 habe ich es auf meinem YouTube-Kanal computerhobby unter dem Titel „Windows10 home x64 Xtreme Compact Installation“ veröffentlicht (siehe Quellen). Es ist die einzige Fassung der Anleitung, spätere gab es nicht.

### Technische Beschreibung

Die Anleitung kombiniert drei Maßnahmen. Alle verwenden nur Werkzeuge vom Windows-Installationsmedium und von Windows selbst (`diskpart`, `setup`, `compact`, `cleanmgr`).

1. **Komprimiertes Laufwerk von Anfang an.** Die Systempartition wird mit `format fs=ntfs label="Win10" quick compress` formatiert. Die NTFS-Komprimierung ist damit schon eingeschaltet, wenn Windows darauf kopiert wird. Auf dem fertigen System ist die Option „Laufwerk komprimieren, um Speicherplatz zu sparen“ angehakt.
2. **Komprimierung des kopierten Systems vor dem ersten Start.** Das Setup wird mit `/noreboot` gestartet und startet deshalb nach dem Kopieren der Dateien nicht neu. In der Eingabeaufforderung des Installationsmediums läuft `compact` auf der Systempartition, die zu diesem Zeitpunkt den Laufwerksbuchstaben `W:` hat. Ein erster Lauf komprimiert die Dateien; ein zweiter, erzwungener Lauf verwendet zusätzlich LZX-Kompression für ausführbare Dateien.
3. **Bereinigung und ein weiterer Lauf auf dem installierten System.** Nach dem ersten Start entfernt die Datenträgerbereinigung (`cleanmgr`) temporäre Dateien und alte Wiederherstellungspunkte. Danach läuft `compact` mit LZX noch einmal, jetzt auf `C:`.

In der frühen Phase bleibt der Rechner vom Netzwerk getrennt. Sonst würden Updates die Festplatte füllen, bevor das System eingerichtet, aufgeräumt und gesichert ist.

#### Partitionsaufbau im Video

| Partition | Größe | Dateisystem | Erstellt mit |
|---|---|---|---|
| EFI (System) | 100 MB | FAT32 | `create partition efi size=100 offset=1024`, `format fs=fat32 quick` |
| MSR (reserviert) | 128 MB | keines, nicht formatiert | `create partition msr size=128` |
| Windows (primär) | Rest der Platte, im Video 28,8 GB | NTFS, Name `Win10`, komprimiert | `create partition primary`, `format fs=ntfs label="Win10" quick compress` |

Die Platte wird mit `convert gpt` auf GPT umgestellt, die Anleitung ist also für den Start im EFI-Betrieb geschrieben.

#### Die compact-Befehle

| Option | Bedeutung |
|---|---|
| `/c` | Dateien komprimieren |
| `/s:"w:"` | auf dem angegebenen Laufwerk samt allen Unterverzeichnissen arbeiten |
| `/i` | bei Fehlern weitermachen |
| `/f` | Komprimierung erzwingen, auch bei bereits komprimierten Dateien |
| `/q` | nur das Wesentliche melden |
| `/exe:lzx` | LZX-Kompression für ausführbare Dateien verwenden |

#### Werte aus dem Video

Alle Größen stehen so da, wie Windows sie anzeigt, in binären Gigabyte (1 GB = 1.073.741.824 Bytes). Sie gelten für Windows 10 Home x64, Build 10586.

| Schritt | Ergebnis |
|---|---|
| Standardinstallation, unkomprimiert | 10.755.219.456 Bytes belegt (10,0 GB) von 28,7 GB |
| Nach dem Verfahren | 6.881.525.760 Bytes belegt (6,40 GB), 36 Prozent weniger |
| Erster `compact`-Lauf auf `W:` | 75.494 Dateien in 20.057 Verzeichnissen; 911.807.422 Bytes gespeichert als 838.759.370 Bytes; Verhältnis 1,1 zu 1 |
| Zweiter `compact`-Lauf auf `W:` mit `/f /exe:lzx` | 99.446 Dateien in 20.056 Verzeichnissen; 13.960.351.036 Bytes gespeichert als 6.517.079.771 Bytes; Verhältnis 2,1 zu 1 |

Die 13,96 Milliarden Bytes vor dem zweiten Lauf sind mehr als die 10,0 GB der fertigen Standardinstallation, weil Windows zu diesem Zeitpunkt noch temporäre Dateien im Hintergrund hat.

### Funktionen

- Spart im Beispiel des Videos etwa 3,6 GB (36 Prozent) auf der Systempartition
- Komprimiert die ganze Systempartition, ausführbare Dateien mit LZX
- Funktioniert vom Windows-Installationsmedium aus nur mit Bordmitteln
- Hält Updates fern, bis das System eingerichtet, aufgeräumt und gesichert ist
- Hinterlässt ein Backup, das als Ausgangspunkt für eine spätere Neuinstallation dienen kann
- Funktioniert mit Windows 10 und 11, Home und Pro

### Voraussetzungen

- Windows-10- oder -11-Installationsmedium (Home oder Pro) auf einem USB-Stick; das Video verwendet Windows 10 Home x64, Build 10586, mit deutschem Setup
- Ein Rechner, der im EFI-Betrieb startet, weil die Anleitung die Platte auf GPT umstellt
- Eine Zielplatte, deren Inhalt gelöscht werden darf
- Laut Video etwa vier Stunden Mehraufwand

### Installation und Verwendung

**Warnung:** Der Befehl `clean` löscht alle Partitionen der gewählten Platte. Alles darauf geht verloren. Vor dem Weitermachen die Plattennummer mit `list disk` prüfen.

1. Vorhandene Netzwerkkabel entfernen und bis zum Schluss keine WLAN-Verbindung aktivieren. So fluten keine Updates die Platte, bevor das System eingerichtet und aufgeräumt ist. Vom USB-Stick booten.
2. Mit `Umschalt+F10` eine Eingabeaufforderung öffnen.
3. Die Platte einrichten. Im Video ist es Datenträger 0, die Nummer an das eigene System anpassen:

```
diskpart
list disk
select disk 0
clean
convert gpt
create partition efi size=100 offset=1024
format fs=fat32 quick
create partition msr size=128
create partition primary
format fs=ntfs label="Win10" quick compress
assign letter=w
exit
```

4. Die Installation in derselben Eingabeaufforderung starten:

```
setup /noreboot /compact
```

5. Im Setup-Fenster die Sprache wählen und auf „Weiter“ klicken, dann die benutzerdefinierte Installation (nur Windows installieren) wählen. Auf der Partitionsseite die große Partition `Win10` auswählen und nur auf „Weiter“ klicken.
6. Wenn das Setup meldet, dass es nach dem Neustart fortgesetzt wird, diese Meldung schließen. Der PC startet wegen `/noreboot` noch nicht neu.
7. In der Eingabeaufforderung die Systempartition in zwei Läufen komprimieren:

```
compact /c /s:"w:" /i /q
compact /c /s:"w:" /i /f /q /exe:lzx
```

8. Die Eingabeaufforderung mit `exit` beenden und das Setup-Fenster schließen (mit „Ja“ bestätigen). Der PC startet neu und macht die Geräte betriebsbereit.
9. Bei der Ersteinrichtung keine WLAN-Verbindung aktivieren.
10. Auf dem Desktop eine Eingabeaufforderung als Administrator öffnen (Rechtsklick auf den Startknopf, „Eingabeaufforderung (Administrator)“, die Benutzerkontensteuerung bestätigen).
11. `cleanmgr` starten. Die zu löschenden Dateien auswählen, dann auf der Registerkarte „Weitere Optionen“ alle Wiederherstellungspunkte bis auf den letzten löschen.
12. Auf dem installierten System noch einmal komprimieren:

```
compact /c /s:"c:" /i /f /exe:lzx
```

13. Fertig. Jetzt ist der Zeitpunkt für ein Backup. Es kann als Ausgangspunkt dienen, falls einmal eine Neuinstallation nötig wird.

### Bekannte Einschränkungen

- Die Größen vorher und nachher weichen bei anderen Windows-Versionen ab; neuere Versionen sind in der Regel größer als ihre Vorgänger.
- Das Video zeigt nur ein System: Windows 10 Home x64, Build 10586, deutsches Setup.
- Die Anleitung löscht die Zielplatte vollständig und verwendet eine GPT-Platte mit EFI-Start.

### Versionsgeschichte

| Version | Datum | Beschreibung |
|---------|-------|--------------|
| einzige Fassung / single release | 2016-02-15 | Video-Anleitung für Windows 10 Home x64, Build 10586; keine späteren Versionen |

---

## References / Quellen

- YouTube, channel computerhobby, video "Windows10 home x64 Xtreme Compact Installation":

<https://www.youtube.com/watch?v=B56LiT6Iq1E>

- YouTube, channel computerhobby, video list: 

<https://www.youtube.com/@computerhobby/videos>

---

## Notes / Hinweise

**EN:** The procedure erases the target disk. As always, no liability.

**DE:** Das Verfahren löscht die Zielplatte. Wie immer keine Haftung.

---

<sub>Project page last updated / Seite zuletzt aktualisiert: 2026-12-05</sub>
