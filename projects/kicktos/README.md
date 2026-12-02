# KickTOS / The German Atari TOS 1.02 on the Amiga 1000

> **EN:** KickTOS is a technology demo that boots the German Atari TOS 1.02 on an Amiga 1000 from a Kickstart disk. Unlike Atari ST emulators, it loads TOS at its original memory address and uses the Amiga hardware for the rest. It never went beyond a cool tech demo.
>
> **DE:** KickTOS ist eine Technologiedemo, die das deutsche Atari TOS 1.02 auf einem Amiga 1000 von einer Kickstart-Diskette bootet. Anders als Atari-ST-Emulatoren lädt es TOS an seine ursprüngliche Speicheradresse und nutzt für den Rest die Amiga-Hardware. Es blieb immer eine coole Techdemo.

## Release Information / Eckdaten

| | |
|---|---|
| **Also known as / Auch bekannt als** | "Atari 1000" (a joke name for the Amiga 1000 running TOS / Scherzname für den Amiga 1000 mit TOS) |
| **Project start / Projektbeginn** | 2008-10 |
| **First shown / Erstmals gezeigt** | 2008-10-25 (demo video and forum thread), announced 2008-10-26 |
| **Latest version / Aktuelle Version** | Internal test version "Pre5" (with mouse, keyboard and more memory); never published / Interne Testversion „Pre5“ (mit Maus, Tastatur und mehr Speicher); nie veröffentlicht |
| **Platform / Plattform** | Amiga 1000 with a pure 68000 (512 KB Chip RAM, or 2 MB with the Rejuvenator); also tested on an Amiga 500 with the ZeusTK, on the Minimig and in WinUAE / Amiga 1000 mit reinem 68000 (512 KB Chip RAM, oder 2 MB mit dem Rejuvenator); auch getestet auf einem Amiga 500 mit der ZeusTK, auf dem Minimig und in WinUAE |
| **Type / Art** | Software (technology demo, Kickstart disk) |
| **Status** | Not completed: remained a technology demo / Nicht abgeschlossen: blieb eine Technologiedemo |
| **Distribution / Verbreitung** | Not published; only shown in a video and in the forum / Nicht veröffentlicht; nur im Video und im Forum gezeigt |
| **License / Lizenz** | Closed source, not published / Closed Source, nicht veröffentlicht |
| **Related projects / Verwandte Projekte** | [TwinKick](../twinkick/) · [KickWork](../kickwork/) · [Holzbrett](../holzbrett/) |

---

## English

### Overview

KickTOS puts the operating system of the Atari ST, the TOS, on the Amiga 1000. The A1000 has no Kickstart ROM: it loads its operating system from a disk into a Writable Control Store (WCS). KickTOS makes use of this: the "Kickstart" disk of KickTOS contains the German Atari TOS 1.02 and a few Amiga-specific routines.

For fun, the Amiga 1000 running TOS got the joke name "**Atari 1000**". In the forum thread, a picture of an Amiga 1000 with an Atari logo shows it.

### Technical Highlights

- Atari TOS runs at its **native ROM address**.
- It is not a classic emulator architecture.
- The **Writable Control Store** of the Amiga 1000 serves as the ROM.
- The Amiga-specific routines fit into the **64 KB** that remain in the WCS.
- The normal RAM remains completely free for the applications.
- Tests on real hardware as well as under WinUAE.

### Why it was made

The Atari ST and the Amiga were competitors, and the relationship between the two systems is complex: a loved enemy that nobody wants to miss. A few aspects explain why the idea was so tempting.

**The history.** After he left Commodore in January 1984, Jack Tramiel bought the consumer division of Atari in July 1984 and brought engineers from Commodore along, among them Shiraz Shivji, who led the design of the Atari ST. On the other side, the Amiga came from Amiga Corporation, founded by Jay Miner, who had designed chips of the Atari 8-bit computers, and Commodore bought the company in 1984. So the teams of the two companies were more or less swapped. (Strictly speaking, the Amiga was developed at Amiga Corporation without Atari's involvement; Atari only gave the company a loan in 1984.) In my view, the ST is, technically, a successor of the C64 approach, and the Amiga a successor of the last 8-bit Atari computers. (Atari itself positioned the ST as the successor of its 8-bit line.)

**The market.** Both computers came onto the market in 1985, very close to each other. The rivalry was a popular topic, in marketing as well as in the demo scene. The Amiga also had to suffer from technically poor Atari ST conversions of game titles.

**The technology.** There are some similarities:

- Both have a Motorola 68000 processor and a bitmap graphics display.
- The first Atari STs also loaded TOS from a disk, before it was put into ROM, much like the Amiga 1000 loads Kickstart.
- The 256 KB WCS of the Amiga 1000 sits at `$FC0000`, exactly in the address range where the Atari ST TOS 1.x begins (TOS 1.02 is 192 KB in size).

The question behind KickTOS was therefore: can the Amiga 1000 boot the Atari TOS at its original address, with the Amiga hardware as a protective base?

Unlike the Atari ST emulators that existed at the time, KickTOS did not emulate the ST. It took a different route: it used the unusual boot architecture of the Amiga 1000 itself and ran the Atari TOS directly in the WCS.

### Historical Significance

In my view, KickTOS shows that the Writable Control Store of the Amiga 1000 is not limited to Kickstart. It can also serve as a writable ROM for a different 68000 operating system. That makes it an unusual alternative use of the boot architecture of the Amiga 1000.

### Project History

| Date | Event |
|---|---|
| 2008-10 | Project start |
| 2008-10-25 | The internal test version "Pre3" and the first public presentation in the A1K forum: a demo video of the Amiga 1000 with the Kickstart prompt, and the TOS disk |
| 2008-10-26 | Announcement on amiga-news.de |
| 2008-11-15 | The project is briefly shown in the international video programme Amitopia TV, which mentions me as "a guy from A1K in Germany" |
| 2008-12 | The graphics output works much better, colours appear. Many bugs remain |
| 2009-12-22 | A photo of KickTOS together with an Indivision ECS in the Amiga 1000 ("test the impossible") |

**The TOS disk.** From the A1K forum member Bender I received an original Atari system disk with the label "TOS". I formatted it for my demo video and, for the camera, wrote the KickTOS data onto it. In the video, you see the Amiga 1000 with the Kickstart prompt, and I briefly hold the TOS disk up to the camera before I put it into the drive.

**The test versions.** The first test version was "Pre3". It was a technology demo, only for the Amiga 1000, with the memory management not yet complete and the keyboard input not functional. It served to test the boot process and the new Kickstart disk. A later internal version, "Pre5", supported input and output with mouse and keyboard and more memory.

**The tests.** KickTOS ran on this hardware:

| Hardware | Notes |
|---|---|
| Amiga 1000 | Basic version with a 68000 and 512 KB Chip RAM |
| Amiga 1000 with the Rejuvenator expansion | With 2 MB Chip RAM |
| Amiga 500 with the ZeusTK ("TK" stands for Turbokarte) | An expansion that was never developed to the end in the A1K forum. In the end, it had a memory expansion, an IDE interface and Softkick (at `$FC0000`), all with a 68000 at 50 MHz. Tests by my friend Scrat |
| Minimig (FPGA Amiga) | Ran an Amiga 500 with a KickTOS ROM file, with 2 MB Chip RAM and a 68000 at 50 MHz. Tests by the forum user Boing4000, R.I.P. |
| WinUAE | Most of the early tests (see below) |

**WinUAE and Toni Wilen.** Many tests ran under WinUAE. In a way, KickTOS was the experimental confirmation for Toni Wilen that the peculiarities of the interrupts of the 68000 are worth emulating exactly. In the course of the experiments, Toni released a beta version with support for 720 KB Atari ST disk images, which made further experiments possible for me. With it I could trigger the colour display, and even run SimCity in colour (without sound).

### Technical Description

The following is taken from my announcement of 2008:

- KickTOS boots TOS 1.02 at the **original memory address**, in contrast to the other Atari ST emulators.
- Since TOS is only 192 KB in size, all Amiga-specific special routines could be placed in memory behind the TOS. The WCS of the Amiga 1000 holds 256 KB, so 64 KB remain for the Amiga-specific routines.
- With the Amiga hardware, TOS is safe from being destroyed by overwriting, and the whole normal memory remains for the applications.
- The version was only a technology demo, because some adaptions of the memory management and the keyboard requests had to be improved.

**Limits.** KickTOS only works with a pure Motorola 68000. Processors from the 68010 to the 68060 are not supported. Faster 68000 variants are possible. Memory expansions are largely unproblematic as long as the memory management is not changed. In theory, the TOS could be moved to an EPROM and used in simple 68000-based Amiga models. In practice, that makes little sense at such an early stage of the development.

<!-- TODO: Der Autor erklärt den technischen Aufbau am Ende ausführlich (Grafik, Diskette, Tastatur, Maus, Speicher; Anpassungsroutinen in den restlichen 64 KB des WCS). -->

### Features

- Boots the German Atari TOS 1.02 on an Amiga 1000
- TOS at its original address, protected by the WCS
- The whole normal memory remains for the applications
- Colour display and, in tests, SimCity in colour (without sound)

### Requirements

- Amiga 1000 with a pure 68000
- A TOS 1.02 (German) supplied by the user; TOS is protected by copyright

TOS is protected by copyright. A tool like the TKG.exe of [TwinKick](../twinkick/) would have been a possible solution: the user brings his own TOS, and the tool creates the boot disk. KickTOS never got that far.

### Known Limitations

- Only with a pure 68000
- Memory management and keyboard input were incomplete in the first versions
- Never published; only a technology demo

### Version History

| Version | Date | Notes |
|---------|------|-------|
| Pre3 | 2008-10-25 | Internal test version, technology demo; memory management incomplete, keyboard not functional |
| Pre5 | later | Internal; mouse, keyboard and more memory |

### Development Status

KickTOS remained a technology demonstration. After Atari TOS had been booted successfully on the Amiga 1000, various hardware tests were done. A finished product was not the aim: the technical challenge and the insight were in the foreground, not a quick release. A complete tool for the end user, comparable to the TKG.exe of TwinKick, was never reached.

### Community Feedback

In the forum thread of the project, the reactions ranged from admiration for the fact that an Atari TOS ran on an Amiga at all, via questions about other Amiga models, CPUs and ROM solutions, to a lot of humour, such as the joke name "Atari 1000". Several users asked whether a version would be released some day. I answered that the technical basis had to work reliably first.

<!-- TODO: Reaktionen auf amiga-news.de (deutsche Fassung des Artikels vom 2008-10-26) ergänzen, falls dort Kommentare standen; der Autor hat die Zahl "rund zwanzig Kommentare" genannt, die englische Fassung zeigt 0 Kommentare. Inhalte der Kommentare liefern. -->

### International Recognition

The project did not stay limited to the A1K forum:

| Date | Where |
|---|---|
| 2008-10-26 | News on amiga-news.de, in German and in English |
| 2008-11 | Mention in Amitopia TV |

<!-- TODO: SCACOM.aktuell 09 (2009, "Amiga goes Atari") nur eintragen, wenn der Autor es bestätigt und Fundstelle liefert. -->

### Related Projects

- [TwinKick](../twinkick/): uses the same WCS technique to run Kickstart 1.3 and 3.1 side by side.
- KickWork: decompresses a Kickstart at runtime into Fast RAM for the Amiga 1000.
- [A1000 ROM Socket](../a1000romsocket/): the CPU-ROM adapter lets the Amiga 1000 run with a Kickstart ROM or with a Kickstart disk.
- [Holzbrett](../holzbrett/): the Amiga 1000 on which the tests ran.

<!-- TODO: Offene technische Fragen des Autors (am Ende zu erklären): Warum gerade TOS 1.02 (deutsch)? Warum nur ein reiner 68000? Welche Teile der Atari-Hardware (Shifter, MFP, ACIA, Diskettencontroller) wurden ersetzt? Wie weit lief GEM (Desktop, Maus, Fenster, Anwendungen)? -->

### Gallery / Galerie

<!-- TODO: Fotos und Links nachreichen (Ablage in images/): Demovideo mit der TOS-Diskette, Amiga 1000 mit KickTOS, Foto mit dem Indivision ECS, Bild "Atari 1000", WinUAE mit SimCity in Farbe. Links zum Demovideo und zum Amitopia-TV-Beitrag werden später ergänzt. -->

### References / Quellen

- amiga-news.de, "KICKTOS: Kickstart disk for the Amiga 1000 with Atari TOS", 26 October 2008: 

<https://amiga-news.de/en/news/AN-2008-10-00067-EN.html>

- amiga-news.de, the same news in German (the page of the German edition): *link to be added*

- A1K forum, thread "< ATARI 1000 > (Ratte)" (presentation, development course and videos): 

<https://www.a1k.org/forum/index.php?threads/13014/>

- Amitopia TV, episode of November 2008: *link to be added*

- Wikipedia (background): 

[Amiga Corporation](https://en.wikipedia.org/wiki/Amiga_Corporation), 

[Amiga 1000](https://en.wikipedia.org/wiki/Amiga_1000), 

[Shiraz Shivji](https://en.wikipedia.org/wiki/Shiraz_Shivji)

**Thanks** to Toni Wilen, who helped especially with the peculiarities of the interrupt handling of the Motorola 68000 during the WinUAE tests, to Bender for the original TOS disk, to Scrat and Boing4000 for the tests.

---

## Deutsch

### Übersicht

KickTOS bringt das Betriebssystem des Atari ST, das TOS, auf den Amiga 1000. Der A1000 hat kein Kickstart-ROM: Er lädt sein Betriebssystem von Diskette in einen Writable Control Store (WCS). KickTOS nutzt das: Die „Kickstart“-Diskette von KickTOS enthält das deutsche Atari TOS 1.02 und einige Amiga-spezifische Routinen.

Zum Spaß bekam der Amiga 1000 mit TOS den Scherznamen „**Atari 1000**“. Im Forenthread zeigt ihn ein Bild eines Amiga 1000 mit Atari-Logo.

### Technische Highlights

- Atari TOS läuft an seiner **nativen ROM-Adresse**.
- Es ist keine klassische Emulatorarchitektur.
- Der **Writable Control Store** des Amiga 1000 dient als ROM.
- Die Amiga-spezifischen Routinen passen in die **64 KB**, die im WCS übrig bleiben.
- Der normale RAM bleibt vollständig für die Anwendungen frei.
- Tests auf echter Hardware wie auch unter WinUAE.

### Warum es entstand

Der Atari ST und der Amiga waren Konkurrenten, und die Verbindung der beiden Systeme ist komplex: ein geliebter Feind, den man nicht missen möchte. Einige Aspekte erklären, warum die Idee so reizvoll war.

**Die Geschichte.** Nachdem er Commodore im Januar 1984 verlassen hatte, kaufte Jack Tramiel im Juli 1984 die Konsumentensparte von Atari und brachte Ingenieure von Commodore mit, darunter Shiraz Shivji, der den Entwurf des Atari ST leitete. Auf der anderen Seite kam der Amiga von der Amiga Corporation, gegründet von Jay Miner, der Chips der Atari-8-Bit-Computer entworfen hatte, und Commodore kaufte die Firma 1984. Die Teams der beiden Firmen waren also mehr oder weniger getauscht. (Genau genommen wurde der Amiga bei der Amiga Corporation ohne Beteiligung von Atari entwickelt; Atari gab der Firma 1984 nur ein Darlehen.) Aus meiner Sicht ist der ST technisch ein Nachfolger des C64-Ansatzes und der Amiga ein Nachfolger der letzten 8-Bit-Atari-Rechner. (Atari selbst positionierte den ST als Nachfolger seiner 8-Bit-Reihe.)

**Der Markt.** Beide Rechner kamen 1985 sehr zeitnah auf den Markt. Die Feindschaft wurde sowohl im Marketing als auch in der Demoszene gern thematisiert. Der Amiga musste außerdem unter technisch schlechten Atari-ST-Portierungen bei Spieletiteln leiden.

**Die Technik.** Es gibt einige Ähnlichkeiten:

- Beide haben einen Motorola-68000-Prozessor und eine Bitmap-Grafik.
- Die ersten Atari ST luden das TOS ebenfalls von Diskette, bevor es ins ROM kam, ganz ähnlich wie der Amiga 1000 das Kickstart lädt.
- Der 256 KB große WCS des Amiga 1000 liegt bei `$FC0000`, genau in dem Adressbereich, in dem das Atari-ST-TOS 1.x beginnt (TOS 1.02 ist 192 KB groß).

Die Frage hinter KickTOS war also: Kann der Amiga 1000 das Atari-TOS an seiner ursprünglichen Adresse booten, mit der Amiga-Hardware als schützender Basis?

Anders als die damals vorhandenen Atari-ST-Emulatoren emulierte KickTOS den ST nicht. Es ging einen anderen Weg: Es nutzte die ungewöhnliche Bootarchitektur des Amiga 1000 selbst und führte das Atari TOS direkt im WCS aus.

### Historische Bedeutung

KickTOS zeigt aus meiner Sicht, dass sich der Writable Control Store des Amiga 1000 nicht nur für Kickstart eignet. Er kann auch als beschreibbares ROM für ein anderes 68000-Betriebssystem dienen. Das ist eine ungewöhnliche alternative Nutzung der Bootarchitektur des Amiga 1000.

### Projektgeschichte

| Datum | Ereignis |
|---|---|
| 2008-10 | Projektbeginn |
| 2008-10-25 | Die interne Testversion „Pre3“ und die erste öffentliche Vorstellung im A1K-Forum: ein Demovideo des Amiga 1000 mit der Kickstart-Aufforderung und die TOS-Diskette |
| 2008-10-26 | Ankündigung auf amiga-news.de |
| 2008-11-15 | Das Projekt wird kurz im internationalen Videomagazin Amitopia TV gezeigt, das mich als „a guy from A1K in Germany“ erwähnt |
| 2008-12 | Die Grafikausgabe funktioniert viel besser, Farben erscheinen. Viele Fehler bleiben |
| 2009-12-22 | Ein Foto von KickTOS zusammen mit einem Indivision ECS im Amiga 1000 („Teste das Unmögliche“) |

**Die TOS-Diskette.** Vom A1K-Forumsmitglied Bender bekam ich eine originale Atari-Systemdiskette mit dem Label „TOS“. Ich habe sie für mein Demovideo formatiert und für die Kamera medienwirksam mit den Daten von KickTOS beschrieben. Im Video sieht man den Amiga 1000 mit der Kickstart-Aufforderung, und ich halte die TOS-Diskette kurz vor die Kamera, bevor ich sie ins Laufwerk schiebe.

**Die Testversionen.** Die erste Testversion war „Pre3“. Sie war eine Technologiedemo, nur für den Amiga 1000, mit noch unvollständiger Speicherverwaltung und nicht funktionsfähiger Tastatureingabe. Sie diente dazu, den Startvorgang und die neue Kickstart-Diskette zu testen. Eine spätere interne Version, „Pre5“, unterstützte Ein- und Ausgabe mit Maus und Tastatur und mehr Speicher.

**Die Tests.** KickTOS lief auf dieser Hardware:

| Hardware | Hinweise |
|---|---|
| Amiga 1000 | Basisversion mit 68000 und 512 KB Chip RAM |
| Amiga 1000 mit der Rejuvenator-Erweiterung | Mit 2 MB Chip RAM |
| Amiga 500 mit der ZeusTK („TK“ steht für Turbokarte) | Eine Erweiterung, die im A1K-Forum nie bis zum Ende entwickelt wurde. Am Ende hatte sie eine Speichererweiterung, eine IDE-Schnittstelle und Softkick (bei `$FC0000`), alles mit einem 68000 mit 50 MHz. Tests meines Freundes Scrat |
| Minimig (FPGA-Amiga) | Betrieb einen Amiga 500 mit einer KickTOS-ROM-Datei, mit 2 MB Chip RAM und einem 68000 mit 50 MHz. Tests des Forennutzers Boing4000, R.I.P. |
| WinUAE | Die meisten frühen Tests (siehe unten) |

**WinUAE und Toni Wilen.** Viele Tests liefen unter WinUAE. KickTOS war für Toni Wilen gewissermaßen die experimentelle Bestätigung, dass die Besonderheiten der Interrupts des 68000 es wert sind, exakt emuliert zu werden. Im Rahmen der Experimente veröffentlichte Toni eine Beta-Version mit Unterstützung für 720-KB-Atari-ST-Diskimages, die mir weitere Experimente ermöglichte. Damit konnte ich die Farbdarstellung auslösen und sogar SimCity in Farbe laufen lassen (ohne Ton).

### Technische Beschreibung

Das Folgende stammt aus meiner Ankündigung von 2008:

- KickTOS bootet TOS 1.02 an der **ursprünglichen Speicheradresse**, im Gegensatz zu den anderen Atari-ST-Emulatoren.
- Da TOS nur 192 KB groß ist, ließen sich alle Amiga-spezifischen Spezialroutinen im Speicher hinter dem TOS unterbringen. Der WCS des Amiga 1000 fasst 256 KB, also bleiben 64 KB für die Amiga-spezifischen Routinen.
- Mit der Amiga-Hardware ist das TOS vor dem Zerstören durch Überschreiben sicher, und der gesamte normale Speicher bleibt für die Anwendungen.
- Die Version war nur eine Technologiedemo, weil einige Anpassungen der Speicherverwaltung und der Tastaturabfragen noch verbessert werden mussten.

**Grenzen.** KickTOS funktioniert nur mit einem reinen Motorola 68000. Prozessoren vom 68010 bis zum 68060 werden nicht unterstützt. Schnellere 68000-Varianten sind möglich. Speichererweiterungen sind weitgehend unproblematisch, solange die Speicherverwaltung nicht verändert wird. Theoretisch ließe sich das TOS in ein EPROM bringen und in einfachen 68000-basierten Amiga-Modellen verwenden. Praktisch ist das bei diesem frühen Entwicklungsstand wenig sinnvoll.

### Funktionen

- Bootet das deutsche Atari TOS 1.02 auf einem Amiga 1000
- TOS an seiner ursprünglichen Adresse, vom WCS geschützt
- Der gesamte normale Speicher bleibt für die Anwendungen
- Farbdarstellung und, in Tests, SimCity in Farbe (ohne Ton)

### Voraussetzungen

- Amiga 1000 mit einem reinen 68000
- Ein vom Anwender bereitgestelltes TOS 1.02 (deutsch); TOS ist urheberrechtlich geschützt

TOS ist urheberrechtlich geschützt. Eine mögliche Lösung wäre ein Werkzeug wie die TKG.exe von [TwinKick](../twinkick/) gewesen: Der Anwender bringt sein eigenes TOS mit, und das Werkzeug erzeugt die Boot-Diskette. So weit ist KickTOS nie gekommen.

### Bekannte Einschränkungen

- Nur mit einem reinen 68000
- Speicherverwaltung und Tastatureingabe waren in den ersten Versionen unvollständig
- Nie veröffentlicht; nur eine Technologiedemo

### Versionsgeschichte

| Version | Datum | Beschreibung |
|---------|-------|--------------|
| Pre3 | 2008-10-25 | Interne Testversion, Technologiedemo; Speicherverwaltung unvollständig, Tastatur nicht funktionsfähig |
| Pre5 | später | Intern; Maus, Tastatur und mehr Speicher |

### Entwicklungsstand

KickTOS blieb eine Technologiedemonstration. Nachdem Atari TOS erfolgreich auf dem Amiga 1000 gebootet worden war, wurden verschiedene Hardwaretests durchgeführt. Ein fertiges Produkt war nicht das Ziel: Im Vordergrund standen die technische Herausforderung und der Erkenntnisgewinn, nicht eine schnelle Veröffentlichung. Ein vollständiges Werkzeug für den Endanwender, vergleichbar mit der TKG.exe von TwinKick, wurde nie erreicht.

### Reaktionen der Community

Im Forenthread des Projekts reichten die Reaktionen von Bewunderung dafür, dass überhaupt ein Atari TOS auf einem Amiga lief, über Fragen zu anderen Amiga-Modellen, CPUs und ROM-Lösungen bis zu viel Humor, etwa dem Scherznamen „Atari 1000“. Mehrere Nutzer fragten, ob irgendwann eine Version veröffentlicht werde. Ich antwortete, dass zuerst die technische Basis zuverlässig funktionieren müsse.

### Internationale Resonanz

Das Projekt blieb nicht auf das A1K-Forum beschränkt:

| Datum | Wo |
|---|---|
| 2008-10-26 | Meldung auf amiga-news.de, in Deutsch und in Englisch |
| 2008-11 | Erwähnung in Amitopia TV |

### Verwandte Projekte

- [TwinKick](../twinkick/): nutzt dieselbe WCS-Technik, um Kickstart 1.3 und 3.1 nebeneinander zu betreiben.
- KickWork: entpackt ein Kickstart zur Laufzeit ins Fast RAM des Amiga 1000.
- [A1000 ROM Socket](../a1000romsocket/): Der CPU-ROM-Adapter lässt den Amiga 1000 mit einem Kickstart-ROM oder mit einer Kickstart-Diskette laufen.
- [Holzbrett](../holzbrett/): der Amiga 1000, auf dem die Tests liefen.

### Quellen

- amiga-news.de, „KICKTOS: Kickstart disk for the Amiga 1000 with Atari TOS“, 26. Oktober 2008: 

<https://amiga-news.de/en/news/AN-2008-10-00067-EN.html>

- amiga-news.de, dieselbe Meldung in Deutsch (Seite der deutschen Ausgabe): *Link wird ergänzt*

- A1K-Forum, Thread „< ATARI 1000 > (Ratte)“ (Vorstellung, Entwicklungsverlauf und Videos): 

<https://www.a1k.org/forum/index.php?threads/13014/>

- Amitopia TV, Folge vom November 2008: *Link wird ergänzt*

- Wikipedia (Hintergrund): 

[Amiga Corporation](https://en.wikipedia.org/wiki/Amiga_Corporation), 

[Amiga 1000](https://en.wikipedia.org/wiki/Amiga_1000), 

[Shiraz Shivji](https://en.wikipedia.org/wiki/Shiraz_Shivji)

**Dank** an Toni Wilen, der besonders bei den Eigenheiten des Interrupt-Handlings des Motorola 68000 während der WinUAE-Tests half, an Bender für die originale TOS-Diskette, an Scrat und Boing4000 für die Tests.

---

<sub>Project page last updated / Seite zuletzt aktualisiert: 2026-12-02</sub>

