# OneShoot / Internal minimal Kickstart 3.1 environment for the Amiga 4000

> **EN:** OneShoot is an internal tool: a self-starting, modified Kickstart 3.1 for the Amiga 4000 with Fast RAM on the mainboard. Started from the Shell, it runs from Chip RAM with only 512 KB, as a system as minimal as an Amiga 500, for running and debugging software.
>
> **DE:** OneShoot ist ein internes Werkzeug: ein selbststartendes, modifiziertes Kickstart 3.1 für den Amiga 4000 mit Fast RAM auf dem Mainboard. Von der Shell gestartet läuft es aus dem Chip RAM mit nur 512 KB, als System, das so minimal ist wie ein Amiga 500, zum Ausführen und Debuggen von Software.

## Release Information / Eckdaten

| | |
|---|---|
| **Project start / Projektbeginn** | 2009-06 |
| **First release / Erste Veröffentlichung** | Never released publicly; first shared with developer colleagues on 2009-06-07 / Nie öffentlich veröffentlicht; am 2009-06-07 erstmals an Entwicklerkollegen weitergegeben |
| **Latest version / Aktuelle Version** | no version number given, single version / keine Versionsnummer angegeben, einzige Version |
| **Also known as / Auch bekannt als** | ONESHOOT (spelling in the forum thread / Schreibweise im Forenthread) |
| **Platform / Plattform** | Amiga 4000 with Fast RAM on the mainboard (not A1200, A3000 etc.) / Amiga 4000 mit Fast RAM auf dem Mainboard (nicht A1200, A3000 usw.) |
| **Type / Art** | Software (executable program, self-starting Kickstart 3.1), internal tool / Software (ausführbares Programm, selbststartendes Kickstart 3.1), internes Werkzeug |
| **Status** | Completed / Abgeschlossen |
| **Distribution / Verbreitung** | Internal only: passed on only to other developers in ongoing projects, via a non-public developer subforum of the A1K forum; never offered as a download / Nur intern: nur an andere Entwickler in laufenden Projekten weitergegeben, über ein nicht öffentliches Entwickler-Unterforum des A1K-Forums; nie als Download angeboten |
| **License / Lizenz** | Closed source (contains a modified Kickstart) / Closed Source (enthält ein modifiziertes Kickstart) |
| **Related projects / Verwandte Projekte** | None (One4All is a tuning tool and not related) / Keine (One4All ist ein Tuning-Tool und nicht verwandt) |

---

## English

### Overview

OneShoot is an executable program that works as a self-starting Kickstart 3.1 for the Amiga 4000. It lets programs run in a very limited environment, which makes finding errors easier. The Kickstart is modified so that only 512 KB of Chip RAM are active. The booted system therefore has no hard disks, no Fast RAM and no expansions, and it is kept as minimal as an Amiga 500, as far as possible. The four floppy drives can still be used.

It works only on a very limited number of machines. OneShoot is an internal tool and was never offered as a download.

### Why it was made

OneShoot was never planned as a product. I had to debug something and needed to limit the environment, so I wanted a system that is as minimal as an Amiga 500, as far as possible. It lets programs run in a very limited environment, which makes finding errors easier. It is an internal by-product that I used only together with other developers in ongoing projects. Apart from this use, I find it rather pointless.

For comparison: ReKick13 is a third-party tool from Aminet and has nothing to do with this project. OneShoot is similar to it, but it is not reset-proof and it uses Kickstart 3.1.

### Background

The occasion was the need to debug something and to limit the environment for it.

### Project History

On 7 June 2009, I put OneShoot into the developer subforum of the A1K forum, which is not visible to everyone, in the thread "Hände hoch .. hier wird geschossen!". I attached it as `ONESHOOT.EXE.PDF`. I added the `.PDF` extension only so that the forum software accepted the file, and my developer colleagues had to remove it after the download. I warned that it probably works only in a very small number of machines. It needs an Amiga 4000 with Fast RAM on the mainboard, and no A1200, A3000 or similar. At the time, I could not say how it behaves with additional memory on accelerator cards, but it should start there as well.

OneShoot stayed an internal tool. I used it only together with other developers in ongoing projects and never offered it as a download.

On 10 June 2009, the forum user boing4000 (R.I.P.) wrote that he might start it on his A4000 with 8 MB onboard Fast RAM. He asked whether all four floppy drives can still be used. I answered on 21 June 2009 that they can. On 29 June 2009, he added the information that TK RAM (MK-II) is included. On 4 July 2009, aPEX asked whether this memory lies from `$0800.0000` upwards. The thread contains no further posts.

### Technical Description

OneShoot is an executable program that works as a self-starting Kickstart. When it is called from the Shell, it stops multitasking and disables interrupts and so on. It then copies the modified Kickstart into a fixed address range in Chip RAM, performs a soft reset and jumps directly into Chip RAM. This starts the OneShoot Kickstart.

In the forum thread, I described this as copying itself via the Fast RAM into Chip RAM during the reset phase. It is similar to ReKick13, a third-party tool from Aminet that is not related to this project, but it is not reset-proof, and it uses Kickstart 3.1.

The Kickstart is modified so that only 512 KB of Chip RAM are activated. The system therefore has no hard disks, no Fast RAM and no expansions. The floppy drives remain available.

### Features

- Self-starting Kickstart 3.1 for the Amiga 4000, started from the Shell
- Runs from Chip RAM
- Only 512 KB Chip RAM active
- No hard disks, no Fast RAM, no expansions: a system as minimal as an Amiga 500, as far as possible
- All four floppy drives can be used

### Requirements

- Amiga 4000 with Fast RAM on the mainboard
- A running system with a Shell, from which OneShoot is started
- Not intended for the A1200, A3000 and other models

### Installation and Usage

OneShoot is started from the Shell. Starting it leads to the restart into the OneShoot Kickstart described above. The forum attachment was named `ONESHOOT.EXE.PDF`. After the download, the `.PDF` extension had to be removed, so that the file is `ONESHOOT.EXE`.

OneShoot was an internal tool and was never offered as a download.

### Known Limitations

- It will certainly work only on a very limited number of machines: an Amiga 4000 with Fast RAM on the mainboard, no A1200, A3000 and so on.
- It is not reset-proof, unlike ReKick13.
- Only 512 KB Chip RAM are active. No hard disks, no Fast RAM, no expansions.
- Additional memory on accelerator cards: boing4000 (R.I.P.) reported that TK RAM (MK-II) is included. At the time, I was not sure whether the memory of the CyberStorm MK II is included via AutoConfig or via the internal memory detection for memory from `$0800.0000` to `$1000.0000`.

### Version History

| Version | Date | Notes |
|---------|------|-------|
| no number given | 2009-06-07 | Only version; passed on to developer colleagues as `ONESHOOT.EXE.PDF` (512.1 KB) via a non-public developer subforum of the A1K forum, never offered publicly |

---

## Deutsch

### Übersicht

OneShoot ist ein ausführbares Programm, das als selbststartendes Kickstart 3.1 für den Amiga 4000 arbeitet. Es ermöglicht die Ausführung von Programmen in einem sehr begrenzten Umfeld, was die Fehlersuche vereinfacht. Das Kickstart ist so modifiziert, dass nur 512 KB Chip RAM aktiv sind. Das gestartete System hat deshalb keine Festplatten, kein Fast RAM und keine Erweiterungen und ist möglichst so minimal wie ein Amiga 500. Die vier Diskettenlaufwerke lassen sich weiterhin benutzen.

Es funktioniert nur auf einer sehr begrenzten Anzahl von Rechnern. OneShoot ist ein internes Werkzeug und wurde nie als Download angeboten.

### Warum es entstand

OneShoot war nie als Produkt geplant. Ich musste etwas debuggen und wollte das Umfeld begrenzen, also brauchte ich ein System, das möglichst so minimal ist wie ein Amiga 500. Es ermöglicht die Ausführung von Programmen in einem sehr begrenzten Umfeld, was die Fehlersuche vereinfacht. Es ist ein internes Nebenprodukt, das ich nur zusammen mit anderen Entwicklern in laufenden Projekten verwendet habe. Abgesehen von diesem Zweck finde ich es ziemlich sinnlos.

Zum Vergleich: ReKick13 ist ein fremdes Aminet-Tool und hat mit diesem Projekt nichts zu tun. OneShoot ähnelt ihm, ist aber nicht resetfest und verwendet Kickstart 3.1.

### Hintergrund

Anlass war die Notwendigkeit, etwas zu debuggen und dafür das Umfeld zu begrenzen.

### Projektgeschichte

Am 7. Juni 2009 habe ich OneShoot im Entwickler-Unterforum des A1K-Forums, das nicht für alle sichtbar ist, im Thread „Hände hoch .. hier wird geschossen!“ eingestellt. Ich habe es als `ONESHOOT.EXE.PDF` angehängt. Die Endung `.PDF` habe ich nur ergänzt, damit die Forensoftware die Datei als Anhang akzeptierte, und meine Entwicklerkollegen mussten sie nach dem Download entfernen. Ich wies darauf hin, dass es vermutlich nur in einer sehr kleinen Zahl von Rechnern funktioniert. Es braucht einen Amiga 4000 mit Fast RAM auf dem Mainboard, also keinen A1200, A3000 oder Ähnliches. Wie es sich mit zusätzlichem Speicher auf Turbokarten verhält, konnte ich damals nicht sagen, es sollte dort aber ebenfalls starten.

OneShoot blieb ein internes Werkzeug. Ich habe es nur zusammen mit anderen Entwicklern in laufenden Projekten verwendet und nie als Download angeboten.

Am 10. Juni 2009 schrieb der Forennutzer boing4000 (R.I.P.), er könne es vielleicht auf seinem A4000 mit 8 MB Fast RAM onboard starten. Er fragte, ob sich noch alle vier Diskettenlaufwerke benutzen lassen. Ich antwortete am 21. Juni 2009, dass das geht. Am 29. Juni 2009 ergänzte er die Information, dass TK-RAM (MK-II) eingebunden wird. Am 4. Juli 2009 fragte aPEX, ob dieser Speicher ab `$0800.0000` aufwärts liegt. Weitere Beiträge enthält der Thread nicht.

### Technische Beschreibung

OneShoot ist ein ausführbares Programm, das als selbststartendes Kickstart arbeitet. Beim Aufruf von der Shell stoppt es das Multitasking und unterbindet Interrupts und so weiter. Danach kopiert es das modifizierte Kickstart in einen festen Adressbereich im Chip RAM, führt einen Soft-Reset aus und springt direkt in das Chip RAM. Damit startet das OneShoot-Kickstart.

Im Forenthread habe ich das so beschrieben, dass es sich in der Resetphase über das Fast RAM ins Chip RAM kopiert. Es ähnelt ReKick13, einem fremden Aminet-Tool, das mit diesem Projekt nichts zu tun hat, ist aber nicht resetfest und verwendet Kickstart 3.1.

Das Kickstart ist so modifiziert, dass nur 512 KB Chip RAM aktiviert werden. Das System hat deshalb keine Festplatten, kein Fast RAM und keine Erweiterungen. Die Diskettenlaufwerke bleiben verfügbar.

### Funktionen

- Selbststartendes Kickstart 3.1 für den Amiga 4000, von der Shell gestartet
- Läuft aus dem Chip RAM
- Nur 512 KB Chip RAM aktiv
- Keine Festplatten, kein Fast RAM, keine Erweiterungen: ein System, möglichst so minimal wie ein Amiga 500
- Alle vier Diskettenlaufwerke nutzbar

### Voraussetzungen

- Amiga 4000 mit Fast RAM auf dem Mainboard
- Ein laufendes System mit Shell, von der aus OneShoot gestartet wird
- Nicht gedacht für A1200, A3000 und andere Modelle

### Installation und Verwendung

OneShoot wird von der Shell aus gestartet. Der Start führt zum oben beschriebenen Neustart in das OneShoot-Kickstart. Der Forenanhang hieß `ONESHOOT.EXE.PDF`. Nach dem Download musste die Endung `.PDF` entfernt werden, sodass die Datei `ONESHOOT.EXE` heißt.

OneShoot war ein internes Werkzeug und wurde nie als Download angeboten.

### Bekannte Einschränkungen

- Es funktioniert sicher nur auf sehr wenigen Rechnern: ein Amiga 4000 mit Fast RAM auf dem Mainboard, kein A1200, A3000 und so weiter.
- Es ist nicht resetfest, anders als ReKick13.
- Nur 512 KB Chip RAM sind aktiv. Keine Festplatten, kein Fast RAM, keine Erweiterungen.
- Zusätzlicher Speicher auf Turbokarten: boing4000 (R.I.P.) meldete, dass TK-RAM (MK-II) eingebunden wird. Ich war damals nicht sicher, ob der Speicher der CyberStorm MK II über AutoConfig oder über die interne Speichererkennung für Speicher von `$0800.0000` bis `$1000.0000` eingebunden wird.

### Versionsgeschichte

| Version | Datum | Beschreibung |
|---------|-------|--------------|
| keine Nummer angegeben | 2009-06-07 | Einzige Version; als `ONESHOOT.EXE.PDF` (512,1 KB) über ein nicht öffentliches Entwickler-Unterforum des A1K-Forums an Entwicklerkollegen weitergegeben, nie öffentlich angeboten |

---

## References / Quellen

- A1K forum, thread "Hände hoch .. hier wird geschossen!", started by Ratte on 2009-06-07, six posts until 2009-07-04: 

<https://www.a1k.org/forum/index.php?threads/16629/>.

First post: 

<https://www.a1k.org/forum/index.php?threads/16629/post-259205>. 

The thread was in a subforum that is not visible any longer. / Der Thread lag in einem Unterforum, das nicht länger erreichbar ist.

---

## Notes / Hinweise

**EN:** Thanks to boing4000 (R.I.P.) for the additional information on TK RAM. OneShoot is closed source and contains a modified Kickstart 3.1, which is not my work. Because of this Kickstart, it stayed an internal tool, passed on only to other developers in ongoing projects, and was never offered as a download.

**DE:** Dank an boing4000 (R.I.P.) für die Zusatzinformation zum TK-RAM. OneShoot ist Closed Source und enthält ein modifiziertes Kickstart 3.1, das nicht von mir stammt. Wegen dieses Kickstart blieb es ein internes Werkzeug, nur an andere Entwickler in laufenden Projekten weitergegeben, und wurde nie als Download angeboten.

---

<sub>Project page last updated / Seite zuletzt aktualisiert: 2026-12-09</sub>
