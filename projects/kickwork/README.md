# KickWork / Kickstart 3.1 from a single boot disk for the Amiga 1000

> **EN:** KickWork 3.1 squeezes a complete Kickstart 3.1, compressed with LZMA, into the 256 KB WCS (Writable Control Storage, also known as WOM, Write Once Memory) of the Amiga 1000. A small routine unpacks it into Fast RAM at `$200000` after the boot disk has been read, and the same disk then loads a Workbench.
>
> **DE:** KickWork 3.1 quetscht ein vollständiges, mit LZMA komprimiertes Kickstart 3.1 in das 256-KB-WCS (Writable Control Storage, auch WOM, Write Once Memory genannt) des Amiga 1000. Nach dem Lesen der Bootdiskette entpackt eine kleine Routine es ins Fast RAM ab `$200000`, und von derselben Diskette wird anschließend eine Workbench geladen.

## Release Information / Eckdaten

| | |
|---|---|
| **Project start / Projektbeginn** | 2008-05 (first documented; the exact start cannot be defined / erstmals belegt; der genaue Start lässt sich nicht bestimmen) |
| **First test version / Erste Testversion** | 2008-06-17 (internal test version / interne Testversion); no official finished version exists / eine offizielle fertige Version gibt es nicht |
| **Latest version / Aktuelle Version** | No official finished version / Keine offizielle fertige Version; latest test version / letzte Testversion: 3.1, newer version by 2008-06-22 / neuere Version bis 2008-06-22 |
| **Platform / Plattform** | Amiga 1000 (original) with at least 512 KB Fast RAM at `$200000` / Amiga 1000 (Original) mit mindestens 512 KB Fast RAM ab `$200000` |
| **Type / Art** | Software |
| **Status** | Technology demo, no official finished version / Technologie-Demo, keine offizielle fertige Version |
| **Distribution / Verbreitung** | No official release; source code of the patch, the reset routine and the LZMA decoder embedded below / Keine offizielle Veröffentlichung; Quelltext von Patch, Resetroutine und LZMA-Decoder unten eingebettet |
| **License / Lizenz** | Never released as a whole, because the packed Kickstart is protected by copyright / Nie als Ganzes veröffentlicht, da das gepackte Kickstart urheberrechtlich geschützt ist |
| **Original / Vorlage** | KickWork 1.x by Rudolph R. Loew (forum name rloew, Amigo Business Computers, commercial), `mkkickwork` by Piru (2007), KickBench (PD, IG1000 disk); my KickWork 3.1 adapts Piru's `trackdisk.device` patch to Kickstart 3.1 / KickWork 1.x von Rudolph R. Loew (Forumname rloew, Amigo Business Computers, kommerziell), `mkkickwork` von Piru (2007), KickBench (PD, IG1000-Diskette); mein KickWork 3.1 passt Pirus `trackdisk.device`-Patch an Kickstart 3.1 an |
| **Related projects / Verwandte Projekte** | [TwinKick](../twinkick/), [KickTOS](../kicktos/), [A1000 ROM Socket](../a1000romsocket/) |


---

## English

### Overview

KickWork 3.1 puts a complete Kickstart 3.1 on one boot disk for the original Amiga 1000. The A1000 has no Kickstart ROM. It reads its Kickstart from disk into a 256 KB memory area, the WCS (Writable Control Storage, also known as WOM, Write Once Memory). Kickstart 3.1 is 512 KB, twice as large. I compressed it with the LZMA algorithm so that it fits into the WCS together with a small decompression and reset routine. After the disk has been read, this routine unpacks Kickstart 3.1 into Fast RAM at `$200000` and starts it. The same disk then loads a small Workbench.

I made KickWork 3.1 available as an internal test version on 17 June 2008 and always called it a technology demo. It works, but on a plain 68000 the unpacking takes almost six minutes at every cold start.

### Why it was made

The question was whether a full Kickstart 3.1 can be made to run on an Amiga 1000 although the machine only has 256 KB of WCS. The difficult part, as I wrote in the forum, was getting the 512 KB ROM into the WCS. I wanted to see whether it works, and not to build an everyday solution. After the first complete run I described the result as working, but not suitable for daily use. As with many Amiga projects, it simply had to be tried out.

The idea of Kickstart and Workbench on one disk is older. A PD tool called KickBench, which I knew from an IG1000 disk, already did something similar in a clumsy way: as I remembered it in the Amiga.org thread, the Kickstart changed the boot block entry for a short time, and a tool in the Workbench startup sequence wrote `KICK` back into the boot block. In the same thread the commercial KickWork disks by Rudolph R. Loew (forum name rloew, Amigo Business Computers) are discussed, and in November 2007 Piru analysed them and wrote his own tool, `mkkickwork`. It patches the `trackdisk.device` so that the disk is also seen as a normal DOS disk. I took this patch from Piru, reworked it together with StingRay and adapted it to Kickstart 3.1. What I added is the rest: the Kickstart 3.1 compressed so that it fits into the 256 KB WCS, the reset routine and the integration of an LZMA decruncher.

I had built TwinKick, a Kickstart 3.1 solution for the A1000, many years earlier. As I wrote in that thread, the point of KickWork 3.1 was a different one: it manages with the 256 KB of the WCS, which I called a playful experiment.

The difference to TwinKick: TwinKick loads an unpacked Kickstart 3.1 into Fast RAM, which is faster than unpacking from the WCS. If the content in Fast RAM is damaged, however, that Kickstart is unusable, while KickWork can unpack Kickstart again from the WCS. The advantage is therefore safety, the disadvantage is the time needed. As a bonus, a mini Workbench fits on the disk as well.


### Background

The Amiga 1000 starts with a Kickstart disk and keeps the operating system kernel in the WCS, which holds 256 KB. Later Amiga models have a 512 KB Kickstart 3.1 in ROM. This difference is the core of the problem. A single disk with Kickstart and Workbench was an obvious wish of A1000 users, and not only since my project. A forum member remembers buying such a KickWork disk around 1987–88; Rudolph R. Loew, its author, wrote that Amigo Business Computers only sold the versions 1.2 and 1.3, and that he also made versions for Kickstart 2.0.4 and 3.0, which keep half of the larger image in the protected memory and half in user RAM. Piru remarked that a 256 KB WCS is not enough for Kickstart 2 or later without a 512 KB WCS hack with a modified A1000 bootstrap or a SKick-like trick for the second half of the ROM, which was out of scope for his tool. KickWork 3.1 goes a different way: the complete Kickstart 3.1, compressed, fits into the 256 KB WCS.

### Project History

I had already taken part in the Amiga.org thread "KickWork" in December 2007. There I wrote that I had used the second longword of the boot block to identify the disk for TwinKick (`KICK` in the first, `TWIN` in the second longword), and that I remembered a PD disk with a different, bad technique on an IG1000 disk; Loew named it KickBench.

The start of the project cannot be defined exactly. On 26 May 2008 I announced in the A1K forum that I had squeezed a complete Kickstart 3.1 into the 256 KB WCS. Thanks to new routines by Joerg Strohmeyer and Jeff Weeks I had been able to keep the `workbench.library`. I had removed 16 KB of code (`card.resource`, `carddisk.resource` and `scsi.device`, that is the PCMCIA and IDE parts of the A600). The remaining 496 KB shrank to 251 KB with LZMA, and the last 5 KB were left for the decruncher and the reset routine. I asked for testers with a normal A1000 and a 2 MB RAM box, without a turbo card.

At the end of May I lost two days to a bug in WinUAE. I worked with the internal UAE debugger, and the unpacked operating system lay in AutoConfig Fast RAM. After loading memory dumps the AutoConfig registers `$e80048` and `$e8004a` had been reset, although the memory was still readable, so I had to write them again by hand. On 2 June 2008 I stated that this is a pure OS 3.1 project for the A1000, a kind of test run. I also explained that LZMA needs very much memory and CPU power when packing (at least 24 MB for a 512 KB Kickstart); I packed on the PC, the "Dose" as PCs used to be called in the retro scene, after DOS.

On 8 June 2008 I adapted Piru's patch of the `trackdisk.device` (`CMD_READ`) to Kickstart 3.1, so that Kickstart 3.1 sees the KickWork disk as a normal DOS disk. StingRay, a forum member, made a size-optimised version of it; I took it over in the thread (see Technical Description). On 10 June I posted the source of the patch in the KickWork thread at Amiga.org. Its header calls it a rework of Piru's KickWork 1.3 for OS 3.1, optimised by StingRay. When a reader doubted that this could work with a 512 KB ROM, I answered on 11 June: 251 KB plus 3 KB for decruncher and reset logic, which leaves about 2 KB for fun stuff. On 12 June I wrote the reset routine, then the decruncher was added, based on an existing LZMA decoder for the 68000. The first run crashed because of a wrong pointer. After that it unpacked, but very slowly.

On 14 June 2008 my A1000 booted from a KickWork 3.1 disk for the first time. I announced it in the Amiga.org thread: Kickstart 3.1 inside a 256 KB WCS, with `scsi`, `card` and `carddisk` overwritten with `$FF`, the `trackdisk.device` extended with KickWork and everything compressed with LZMA to 251 KB. I posted the reset code there as well. The same day I sent a first, still faulty beta to the forum member Evillord68 for a private test. It still had unfinished checksum checks and unpacked at every reset. On 15 June he reported that it runs and takes about five minutes. I found that result sobering. I asked StingRay whether a small picture with a sound loop could fit into 2 to 3 KB, so that the long unpacking would at least show life. The intro was never built; it stayed an idea.

On 17 June 2008 I released the internal test version, together with the Workbench part on the same disk. That evening I measured the whole process on my own A1000 (see Technical Description). A newer version, mentioned on 22 June 2008, contains the patch as in the posted listing. The feedback until October 2008 was small. On 25 October 2008 I asked whether anybody uses it permanently; the answers were that it had been tested several times and that it runs fine, but that the A1000 is rarely used.

In September 2012 a forum member wrote in the Amiga.org thread that booting Kickstart 3.1 this way was, he thought, something only I had done. Another member found Workbench 3.1 booting from a KickWork disk very cool.

I also considered an everyday variant for later: replace the `workbench.library` with `wbfind` to reduce the Kickstart from 496 KB to 428 KB, and use a faster decruncher (RAR or LHA). That variant was not realised.


### Technical Description

#### Memory and boot sequence

The A1000 first reads the compressed Kickstart (256 KB) from the disk into its WCS. This took about 30 seconds in my measurement. The WCS then contains the Kickstart header, the reset routine and the LZMA decruncher, together with the compressed operating system. The decruncher takes `$8B0` bytes (2224 bytes, 2.17 KB), which leaves little room within the 5 KB.

The reset routine (version posted in the Amiga.org thread on 2008-06-14) works as follows:

1. It sets a temporary stack at `$400`, switches off all interrupts and all DMA, initialises the serial port with 9600 baud and the display.
2. It tests for Fast RAM at `$200000` by writing and reading back the markers `KICK` and `WORK`. If nothing is found, it activates the first AutoConfig board with the registers `$e80048` and `$e8004a` and tests again.
3. If there is still no Fast RAM, the screen turns red and the power LED blinks, then the machine resets.
4. If there is memory, it forms a checksum over the 512 KB from `$200000` to `$27ffff`. A valid checksum means that Kickstart 3.1 is already in Fast RAM, and the routine jumps to `$200002` at once. Otherwise it unpacks, checks again and starts Kickstart.

So the long unpacking only happens when Kickstart is not in Fast RAM yet, at a cold start. A reset keeps the unpacked Kickstart. If it is lost, the restoration from the compressed copy takes about 5 minutes and 55 seconds.

#### Compression

The Kickstart 3.1 image has 512 KB. I removed 16 KB (`card.resource`, `carddisk.resource`, `scsi.device`; in the image they are overwritten with `$FF`, as I wrote in the Amiga.org thread), which leaves 496 KB. LZMA brings this down to 251 KB. The remaining 5 KB are for decruncher and reset routine (in the Amiga.org thread I counted 3 KB for them and about 2 KB free), which makes exactly 256 KB. All usual Amiga crunchers I tried were clearly worse, by 10 to 20 percent. LZO is faster but packs worse, and the memory is short. The LZMA decoder is based on the port of LZMA to the Amiga by Joerg Strohmeyer. Doobrey (Jeff Weeks) did the research and the rework for the PhxAss assembler. The decoder source is embedded below (see Source Code). StingRay pointed out that it is disassembled C code, and that LZMA is not made for a bare 68000.


#### The `trackdisk.device` patch

The idea and the first implementation of this patch come from Piru's `mkkickwork`. According to his description in the Amiga.org thread, the patch hooks `CMD_READ` of the `trackdisk.device`. The Kickstart uses this command at boot to read the first blocks of the disk, and later to identify the file system of an inserted disk. If the patch finds the `KICK` identifier in the boot block, it returns a valid DOS boot block instead, so that the system sees a bootable DOS disk and not `df0:KICK`. Piru's version is small enough to sit over the copyright notice at the start of the ROM image.

The Kickstart 3.1 version posted in the thread does the same inside the original read routine; according to the source comments it replaces code at `$FC57D6`. Its header says: OS 3.1 rework by Ratte, optimised by StingRay, based on Piru's KickWork 1.3. It looks at the unit data: track 0 and sector 0 or 1. On sector 0 it checks the markers `KICK` and `WORK` (and a following zero long word). If they match, it writes an OS 2.x style DOS boot block into the buffer and fills the rest of the sector with zeros. On sector 1 it checks the Kickstart header (`$11114ef9`, `$00fc00d2`, `$0000ffff`) and the DOS boot block before it, and fills sector 1 with zeros. In this way Kickstart 3.1 sees a normal DOS disk and loads the Workbench from the same disk. In all other cases the original routine runs. In the thread a tester reports about disks made with Piru's tool that such a disk only opens as a DOS disk in the Workbench when Kickstart was booted from that disk, and shows up as a Kick disk otherwise. According to StingRay's comment, the original version had 298 bytes, and his optimised version is 58 bytes shorter. It has an optional `SAFEMODE` switch that makes the code slightly larger and keeps all registers unchanged.\n\nIn the same way as in TwinKick, the disk is recognised by two longwords at the start of the boot block. TwinKick uses `KICK` in the first and `TWIN` in the second longword. KickWork 3.1 uses the same technique, but checks `WORK` in the second longword, to be sure that it is a KickWork disk.\1 the source posted in the Amiga.org thread on 2008-06-10 and on Piru's description in the same thread (not compared with the released test version). Please check. Should the source of the patch and the reset code also go into the repository? -->

#### Measured times (my A1000, 2008-06-17)

| Time since power-on | Step |
|---|---|
| 0:00–0:15 | Until the A1000 starts booting the Kickstart from the disk |
| 0:15–0:30 | Until the "normal" 256 KB Kickstart has been read |
| 0:30–6:25 | Unpacking Kickstart from the WCS into RAM (colour flicker) |
| 6:25–6:33 | Until the Workbench is up |

Evillord68 measured "exactly five minutes" for the unpacking with an earlier version. 

### Features

- Complete Kickstart 3.1 (including the `workbench.library`) for the A1000, from one disk
- Only the PCMCIA and IDE drivers of the A600 are removed
- Works with or without AutoConfig for the Fast RAM
- Workbench on the same disk, adjustable (only SysInfo on it in the test version)
- Reset keeps the unpacked Kickstart; unpacking only at cold start or after loss of the Kickstart
- Red screen and blinking power LED if the Fast RAM is missing or unusable

### Requirements

- Original Amiga 1000
- At least 512 KB Fast RAM from `$200000`, AutoConfig or not (tested with a 2 MB RAM box; I wrote that 8 MB also works, and that all A1000 that ran with TwinKick 3.1 should be fine)
- Disk drive and a disk written with the program from the archive

### Usage

There is no official release and no public tool to create the disk. KickWork 3.1 was only used on my own A1000 and by a few testers. This is how it behaves:

1. Boot the A1000 from the KickWork 3.1 disk. After loading, there are about five minutes of colour flicker while Kickstart 3.1 is unpacked.
2. If the disk stays in the drive, the Workbench is loaded from the same disk. This Workbench can be adapted.

If the screen stays red and the power LED blinks, something is wrong (probably no usable Fast RAM).

### Known Limitations

- Unpacking takes almost six minutes (5:55) at every cold start on a plain 68000.
- A "technology demo", not a daily solution.
- Only the Kickstart 3.1 variant for the A1000; no later versions or other Kickstart versions in the thread.
- Reports from testers: it ran for Evillord68 (also with a 68010 CPU) and for boing4000 (R.I.P.), but not for Amiga_4000 (the disk asked for the Kickstart disk again; no cause found in the thread).
- The PCMCIA and IDE driver of the A600 were removed, so they are not available.

### Version History

| Version | Date | Notes |
|---------|------|-------|
| 3.1 beta | 2008-06-14 | Private test version for one tester, never published; checksum checks unfinished, unpacked at every reset |
| 3.1 test version | 2008-06-17 | Internal test version, not an official release; 5:55 minutes unpacking, 6:33 minutes from power-on to Workbench |
| 3.1 (newer version) | by 2008-06-22 | Internal test version; contains the patch as in the posted source listing |

---

## Deutsch

### Übersicht

KickWork 3.1 bringt ein vollständiges Kickstart 3.1 auf eine einzige Bootdiskette für den originalen Amiga 1000. Der A1000 hat kein Kickstart-ROM. Er liest sein Kickstart von Diskette in einen 256 KB großen Speicherbereich, das WCS (Writable Control Storage, auch WOM, Write Once Memory genannt). Kickstart 3.1 hat 512 KB und ist damit doppelt so groß. Ich habe es mit dem LZMA-Algorithmus komprimiert, damit es zusammen mit einer kleinen Entpack- und Resetroutine ins WCS passt. Nach dem Lesen der Diskette entpackt diese Routine Kickstart 3.1 ins Fast RAM ab `$200000` und startet es. Von derselben Diskette wird dann eine kleine Workbench geladen.

Ich habe KickWork 3.1 am 17. Juni 2008 als interne Testversion bereitgestellt und immer als Technologie-Demo bezeichnet. Es funktioniert, aber das Entpacken dauert auf einem reinen 68000 bei jedem Kaltstart fast sechs Minuten.

### Warum es entstand

Die Frage war, ob sich ein vollständiges Kickstart 3.1 auf einem Amiga 1000 zum Laufen bringen lässt, obwohl die Maschine nur 256 KB WCS hat. Der schwierige Teil war, wie ich im Forum geschrieben habe, das 512-KB-ROM ins WCS zu bekommen. Ich wollte sehen, ob es geht, und keine Alltagslösung bauen. Nach dem ersten vollständigen Durchlauf habe ich das Ergebnis als funktionsfähig, aber nicht alltagstauglich beschrieben. Wie bei vielen Amiga-Projekten musste es einfach einmal ausprobiert werden.

Die Idee, Kickstart und Workbench auf einer Diskette zu vereinen, ist älter. Ein PD-Werkzeug namens KickBench, das ich von einer IG1000-Diskette kannte, machte schon etwas Ähnliches auf umständliche Weise: Wie ich es im Amiga.org-Thread in Erinnerung hatte, änderte das Kickstart kurz den Bootblock-Eintrag, und ein Werkzeug in der Startup-Sequence der Workbench schrieb `KICK` wieder in den Bootblock. In demselben Thread werden die kommerziellen KickWork-Disketten von Rudolph R. Loew (Forumname rloew, Amigo Business Computers) besprochen, und im November 2007 hat Piru sie analysiert und ein eigenes Werkzeug geschrieben, `mkkickwork`. Es patcht das `trackdisk.device`, damit die Diskette auch als normale DOS-Diskette erkannt wird. Diesen Patch habe ich von Piru übernommen, zusammen mit StingRay überarbeitet und an Kickstart 3.1 angepasst. Hinzugekommen ist von mir der Rest: das so komprimierte Kickstart 3.1, dass es ins 256-KB-WCS passt, die Resetroutine und die Einbindung eines LZMA-Decrunchers.

TwinKick, eine Kickstart-3.1-Lösung für den A1000, hatte ich viele Jahre früher gebaut. Wie ich in diesem Thread schrieb, ging es bei KickWork 3.1 um etwas anderes: Es kommt mit den 256 KB des WCS aus, was ich als spielerisches Experiment bezeichnet habe.

Der Unterschied zu TwinKick: TwinKick lädt ein ungepacktes Kickstart 3.1 ins Fast RAM, was schneller geht als das Entpacken aus dem WCS. Wird der Inhalt im Fast RAM beschädigt, ist dieses Kickstart jedoch unbrauchbar, während KickWork das Kickstart aus dem WCS neu entpacken kann. Der Vorteil ist also die Sicherheit, der Nachteil die benötigte Zeit. Als Bonus passt zusätzlich eine Mini-Workbench auf die Diskette.


### Hintergrund

Der Amiga 1000 startet mit einer Kickstart-Diskette und hält den Betriebssystemkern im WCS, das 256 KB fasst. Spätere Amiga-Modelle haben ein 512 KB großes Kickstart 3.1 im ROM. Dieser Unterschied ist der Kern des Problems. Eine einzige Diskette mit Kickstart und Workbench war schon lange ein naheliegender Wunsch von A1000-Nutzern, und nicht erst seit meinem Projekt. Ein Forumsmitglied erinnert sich, um 1987–88 eine solche KickWork-Diskette gekauft zu haben; Rudolph R. Loew, ihr Autor, schrieb, dass Amigo Business Computers nur die Versionen 1.2 und 1.3 verkauft hat und dass er auch Versionen für Kickstart 2.0.4 und 3.0 gemacht hat, die die Hälfte des größeren Images im geschützten Speicher und die Hälfte im Anwender-RAM halten. Piru merkte an, dass ein 256-KB-WCS für Kickstart 2 und später nicht reicht, ohne einen 512-KB-WCS-Hack mit geändertem A1000-Bootstrap oder einen SKick-artigen Trick für die zweite Hälfte des ROMs, was außerhalb des Umfangs seines Werkzeugs lag. KickWork 3.1 geht einen anderen Weg: Das komplette, komprimierte Kickstart 3.1 passt ins 256-KB-WCS.

### Projektgeschichte

Schon im Dezember 2007 habe ich mich am Amiga.org-Thread „KickWork“ beteiligt. Dort schrieb ich, dass ich das zweite Langwort des Bootblocks benutzt hatte, um die Diskette für TwinKick zu erkennen (`KICK` im ersten, `TWIN` im zweiten Langwort), und dass ich mich an eine PD-Diskette mit einer anderen, schlechten Technik auf einer IG1000-Diskette erinnere; Loew nannte sie KickBench.

Der Start des Projekts lässt sich nicht genau bestimmen. Am 26. Mai 2008 habe ich im A1K-Forum angekündigt, dass ich ein vollständiges Kickstart 3.1 ins 256-KB-WCS gequetscht hatte. Dank neuer Routinen von Joerg Strohmeyer und Jeff Weeks konnte ich die `workbench.library` behalten. Ich hatte 16 KB Code entfernt (`card.resource`, `carddisk.resource` und `scsi.device`, also die PCMCIA- und IDE-Teile des A600). Die übrigen 496 KB schrumpften mit LZMA auf 251 KB, und die restlichen 5 KB blieben für den Decruncher und die Resetroutine. Ich suchte Tester mit einem normalen A1000 und einer 2-MB-RAM-Box, ohne Turbokarte.

Ende Mai habe ich zwei Tage an einem Fehler in WinUAE verloren. Ich arbeitete mit dem internen UAE-Debugger, und das entpackte Betriebssystem lag im AutoConfig-Fast-RAM. Nach dem Laden von Speicherabbildern waren die AutoConfig-Register `$e80048` und `$e8004a` zurückgesetzt, obwohl der Speicher weiter lesbar war, und ich musste sie von Hand neu beschreiben. Am 2. Juni 2008 stellte ich klar, dass es ein reines OS-3.1-Projekt für den A1000 ist, eine Art Testlauf. Außerdem erklärte ich, dass LZMA beim Packen sehr viel Speicher und Rechenleistung braucht (mindestens 24 MB für ein 512-KB-Kickstart); ich habe auf dem PC gepackt, der „Dose“, wie PCs in der Retroszene früher hießen, abgeleitet von DOS.

Am 8. Juni 2008 habe ich Pirus Patch des `trackdisk.device` (`CMD_READ`) an Kickstart 3.1 angepasst, damit Kickstart 3.1 die KickWork-Diskette als normale DOS-Diskette sieht. Das Forumsmitglied StingRay machte eine größenoptimierte Version davon, die ich im Thread übernommen habe (siehe Technische Beschreibung). Am 10. Juni habe ich den Quelltext des Patches im Thread „KickWork“ auf Amiga.org gepostet. Sein Kopf nennt ihn eine Überarbeitung von Pirus KickWork 1.3 für OS 3.1, optimiert von StingRay. Als ein Leser bezweifelte, dass das mit einem 512-KB-ROM gehen kann, antwortete ich am 11. Juni: 251 KB plus 3 KB für Decruncher und Resetlogik, das lässt etwa 2 KB für Spielereien frei. Am 12. Juni schrieb ich die Resetroutine, danach kam der Decruncher dazu, der auf einem vorhandenen LZMA-Decoder für den 68000 beruht. Der erste Lauf stürzte wegen eines falschen Zeigers ab. Danach entpackte es, aber sehr langsam.

Am 14. Juni 2008 hat mein A1000 zum ersten Mal von einer KickWork-3.1-Diskette gebootet. Ich habe das im Amiga.org-Thread angekündigt: Kickstart 3.1 in einem 256-KB-WCS, mit `scsi`, `card` und `carddisk` mit `$FF` überschrieben, dem um KickWork erweiterten `trackdisk.device` und allem mit LZMA auf 251 KB komprimiert. Auch den Resetcode habe ich dort gepostet. Am selben Tag schickte ich dem Forumsmitglied Evillord68 eine erste, noch fehlerhafte Beta zum privaten Test. Die Prüfsummen waren noch nicht fertig, und es entpackte bei jedem Reset. Am 15. Juni meldete er, dass es läuft und etwa fünf Minuten dauert. Ich fand das Ergebnis ernüchternd. Ich fragte StingRay, ob in 2 bis 3 KB ein kleines Bild mit Soundschleife Platz hätte, damit das lange Entpacken wenigstens ein Lebenszeichen zeigt. Das Intro wurde nie erstellt; es blieb eine Idee.

Am 17. Juni 2008 habe ich die interne Testversion bereitgestellt, zusammen mit dem Workbench-Teil auf derselben Diskette. Am Abend habe ich den ganzen Ablauf an meinem eigenen A1000 gemessen (siehe Technische Beschreibung). Eine neuere Version, die am 22. Juni 2008 erwähnt wird, enthält den Patch so, wie er im geposteten Quelltext steht. Die Rückmeldungen bis Oktober 2008 waren spärlich. Am 25. Oktober 2008 fragte ich, ob jemand es dauerhaft nutzt; die Antworten waren, dass es mehrfach getestet wurde und gut läuft, der A1000 aber selten benutzt wird.

Im September 2012 schrieb ein Forumsmitglied im Amiga.org-Thread, Kickstart 3.1 auf diese Weise zu booten habe seiner Meinung nach nur ich gemacht. Ein anderes fand es sehr cool, Workbench 3.1 von einer KickWork-Diskette zu booten.

Für später hatte ich noch eine Alltagsvariante überlegt: die `workbench.library` durch `wbfind` ersetzen, um das Kickstart von 496 KB auf 428 KB zu verkleinern, und einen schnelleren Decruncher (RAR oder LHA) verwenden. Diese Variante wurde nicht umgesetzt.


### Technische Beschreibung

#### Speicher und Bootablauf

Der A1000 liest zuerst das komprimierte Kickstart (256 KB) von der Diskette in sein WCS. Das dauerte in meiner Messung etwa 30 Sekunden. Im WCS liegen dann der Kickstart-Header, die Resetroutine und der LZMA-Decruncher, zusammen mit dem komprimierten Betriebssystem. Der Decruncher belegt `$8B0` Bytes (2224 Bytes, 2,17 KB), das lässt innerhalb der 5 KB wenig Luft.

Die Resetroutine (im Amiga.org-Thread am 2008-06-14 geposteter Stand) arbeitet so:

1. Sie setzt einen temporären Stack auf `$400`, schaltet alle Interrupts und die gesamte DMA ab, initialisiert die serielle Schnittstelle mit 9600 Baud und die Anzeige.
2. Sie prüft das Fast RAM bei `$200000`, indem sie die Markierungen `KICK` und `WORK` schreibt und zurückliest. Wird nichts gefunden, aktiviert sie die erste AutoConfig-Karte über die Register `$e80048` und `$e8004a` und prüft erneut.
3. Gibt es dann immer noch kein Fast RAM, wird der Bildschirm rot, die Power-LED blinkt, und die Maschine macht einen Reset.
4. Ist Speicher vorhanden, bildet sie eine Prüfsumme über die 512 KB von `$200000` bis `$27ffff`. Eine gültige Prüfsumme bedeutet, dass Kickstart 3.1 schon im Fast RAM liegt, und die Routine springt sofort nach `$200002`. Sonst entpackt sie, prüft erneut und startet das Kickstart.

Das lange Entpacken findet also nur statt, wenn das Kickstart noch nicht im Fast RAM liegt, nämlich beim Kaltstart. Ein Reset behält das entpackte Kickstart. Geht es verloren, dauert die Wiederherstellung aus der komprimierten Kopie etwa 5 Minuten und 55 Sekunden.

#### Komprimierung

Das Kickstart-3.1-Image hat 512 KB. Ich habe 16 KB entfernt (`card.resource`, `carddisk.resource`, `scsi.device`; im Image sind sie mit `$FF` überschrieben, wie ich im Amiga.org-Thread schrieb), es bleiben 496 KB. LZMA bringt das auf 251 KB. Die restlichen 5 KB sind für Decruncher und Resetroutine (im Amiga.org-Thread habe ich 3 KB dafür und etwa 2 KB frei gezählt), das ergibt genau 256 KB. Alle üblichen Amiga-Cruncher, die ich ausprobiert habe, waren deutlich schlechter, um 10 bis 20 Prozent. LZO ist schneller, packt aber schlechter, und der Speicher ist knapp. Der LZMA-Decoder beruht auf der Portierung von LZMA auf den Amiga durch Joerg Strohmeyer. Doobrey (Jeff Weeks) hat die Recherche und die Überarbeitung für den Assembler PhxAss gemacht. Der Quelltext des Decoders ist unten eingebettet (siehe Quelltext). StingRay wies darauf hin, dass es disassemblierter C-Code ist und dass LZMA nicht für einen nackten 68000 gemacht wurde.


#### Der Patch des `trackdisk.device`

Idee und erste Umsetzung dieses Patches stammen aus Pirus `mkkickwork`. Nach seiner Beschreibung im Amiga.org-Thread hakt sich der Patch in `CMD_READ` des `trackdisk.device` ein. Das Kickstart benutzt diesen Befehl beim Booten, um die ersten Blöcke der Diskette zu lesen, und später, um das Dateisystem einer eingelegten Diskette zu erkennen. Findet der Patch im Bootblock die Kennung `KICK`, liefert er stattdessen einen gültigen DOS-Bootblock zurück, sodass das System eine bootfähige DOS-Diskette sieht und nicht `df0:KICK`. Pirus Version ist so klein, dass sie über den Copyright-Hinweis am Anfang des ROM-Images passt.

Die im Thread gepostete Kickstart-3.1-Fassung macht dasselbe innerhalb der ursprünglichen Leseroutine; laut den Quelltext-Kommentaren ersetzt sie Code bei `$FC57D6`. Ihr Kopf sagt: OS-3.1-Überarbeitung von Ratte, optimiert von StingRay, basierend auf Pirus KickWork 1.3. Sie wertet die Unit-Daten aus: Track 0 und Sektor 0 oder 1. Bei Sektor 0 prüft sie die Markierungen `KICK` und `WORK` (und ein folgendes Null-Langwort). Passen sie, schreibt sie einen DOS-Bootblock im Stil von OS 2.x in den Puffer und füllt den Rest des Sektors mit Nullen. Bei Sektor 1 prüft sie den Kickstart-Header (`$11114ef9`, `$00fc00d2`, `$0000ffff`) und den DOS-Bootblock davor und füllt Sektor 1 mit Nullen. So sieht Kickstart 3.1 eine normale DOS-Diskette und lädt die Workbench von derselben Diskette. In allen anderen Fällen läuft die Originalroutine. Im Thread berichtet ein Tester über Disketten, die mit Pirus Werkzeug erstellt wurden, dass sich eine solche Diskette in der Workbench nur dann als DOS-Diskette öffnen lässt, wenn das Kickstart von dieser Diskette gebootet wurde, sonst erscheint sie als Kick-Diskette. Laut StingRays Kommentar hatte die ursprüngliche Version 298 Bytes, und seine optimierte Version ist 58 Bytes kürzer. Sie hat einen optionalen Schalter `SAFEMODE`, der den Code etwas größer macht und alle Register unverändert lässt.\n\nWie bei TwinKick wird die Diskette an zwei Langwörtern am Anfang des Bootblocks erkannt. TwinKick verwendet `KICK` im ersten und `TWIN` im zweiten Langwort. KickWork 3.1 verwendet dieselbe Technik, prüft im zweiten Langwort aber `WORK`, um sicherzugehen, dass es sich um eine KickWork-Diskette handelt.\1 dem am 2008-06-10 im Amiga.org-Thread geposteten Quelltext und auf Pirus Beschreibung im selben Thread (nicht mit der veröffentlichten Testversion verglichen). Bitte prüfen. Sollen Quelltext von Patch und Resetcode auch ins Repository? -->

#### Gemessene Zeiten (mein A1000, 2008-06-17)

| Zeit seit dem Einschalten | Schritt |
|---|---|
| 0:00–0:15 | Bis der A1000 beginnt, das Kickstart von der Diskette zu booten |
| 0:15–0:30 | Bis das „normale“ 256-KB-Kickstart gelesen ist |
| 0:30–6:25 | Entpacken des Kickstarts aus dem WCS ins RAM (Farbflackern) |
| 6:25–6:33 | Bis die Workbench oben ist |

Evillord68 maß mit einer früheren Version „genau fünf Minuten“ für das Entpacken.

### Funktionen

- Vollständiges Kickstart 3.1 (mit `workbench.library`) für den A1000, von einer Diskette
- Nur die PCMCIA- und IDE-Treiber des A600 sind entfernt
- Funktioniert mit oder ohne AutoConfig für das Fast RAM
- Workbench auf derselben Diskette, anpassbar (in der Testversion nur SysInfo)
- Ein Reset behält das entpackte Kickstart; Entpacken nur beim Kaltstart oder nach Verlust des Kickstarts
- Roter Bildschirm und blinkende Power-LED, wenn das Fast RAM fehlt oder unbrauchbar ist

### Voraussetzungen

- Originaler Amiga 1000
- Mindestens 512 KB Fast RAM ab `$200000`, AutoConfig oder nicht (getestet mit einer 2-MB-RAM-Box; ich schrieb, dass auch 8 MB laufen und dass alle A1000, die mit TwinKick 3.1 liefen, in Ordnung sein sollten)
- Diskettenlaufwerk und eine mit dem Programm aus dem Archiv beschriebene Diskette

### Verwendung

Es gibt keine offizielle Veröffentlichung und kein öffentliches Werkzeug, um die Diskette zu erstellen. KickWork 3.1 wurde nur an meinem eigenen A1000 und von einigen Testern benutzt. So verhält es sich:

1. Den A1000 von der KickWork-3.1-Diskette starten. Nach dem Laden gibt es etwa fünf Minuten Farbflackern, während Kickstart 3.1 entpackt wird.
2. Bleibt die Diskette im Laufwerk, wird die Workbench von derselben Diskette geladen. Diese Workbench kann man anpassen.

Bleibt der Bildschirm rot und blinkt die Power-LED, stimmt etwas nicht (wahrscheinlich kein brauchbares Fast RAM).

### Bekannte Einschränkungen

- Das Entpacken dauert bei jedem Kaltstart auf einem reinen 68000 fast sechs Minuten (5:55).
- Eine Technologie-Demo, keine Alltagslösung.
- Nur die Kickstart-3.1-Variante für den A1000; im Thread keine späteren Versionen und keine anderen Kickstart-Versionen.
- Rückmeldungen der Tester: Bei Evillord68 lief es (auch mit einer 68010-CPU) und bei boing4000 (R.I.P.), bei Amiga_4000 nicht (die Diskette verlangte wieder die Kickstart-Diskette; im Thread wurde keine Ursache gefunden).
- Die PCMCIA- und IDE-Treiber des A600 sind entfernt und stehen nicht zur Verfügung.

### Versionsgeschichte

| Version | Datum | Beschreibung |
|---------|-------|--------------|
| 3.1 Beta | 2008-06-14 | Private Testversion für einen Tester, nie veröffentlicht; Prüfsummen unfertig, entpackte bei jedem Reset |
| 3.1 Testversion | 2008-06-17 | Interne Testversion, keine offizielle Veröffentlichung; 5:55 Minuten Entpacken, 6:33 Minuten vom Einschalten bis zur Workbench |
| 3.1 (neuere Version) | bis 2008-06-22 | Interne Testversion; enthält den Patch so, wie er im geposteten Quelltext steht |

---

## Gallery / Galerie

### Photos / Fotos

No photos or screenshots are available here; the boot phases can be watched in a video: [A1000 KICKWORK 3.1](https://www.youtube.com/watch?v=GSl5rkeleRQ) (YouTube). / Hier gibt es keine Fotos oder Screenshots; die Bootphasen lassen sich in einem Video ansehen: [A1000 KICKWORK 3.1](https://www.youtube.com/watch?v=GSl5rkeleRQ) (YouTube).

### Documents / Dokumente

No documents. / Keine Dokumente.

---

## Downloads

There is no download. KickWork 3.1 was never released as a whole, because the packed Kickstart is protected by copyright. / Es gibt keinen Download. KickWork 3.1 wurde nie als Ganzes veröffentlicht, weil das gepackte Kickstart urheberrechtlich geschützt ist.

The finished KickWork differs from the material on this page only by the packed ROM file (copyright) and by the assembly of the remaining components. Programmers can build their own KickWork from the information and the sources given here. / Die fertige KickWork unterscheidet sich vom Material auf dieser Seite nur durch das gepackte ROM-File (Copyright) und das Zusammenfügen der restlichen Komponenten. Programmierer können mit den hier gelieferten Informationen und Quelltexten selbst eine KickWork bauen.

---

## Source Code / Quelltext

The sources below are the actual work behind KickWork 3.1. They were presented by the different partial authors in the forums, or they are parts of the archives. None of them carries a license note of its own. / Die folgenden Quelltexte sind die eigentliche Arbeit hinter KickWork 3.1. Sie wurden von den verschiedenen Teilautoren in den Foren vorgestellt oder sind Teile der Archive. Keiner von ihnen trägt einen eigenen Lizenzhinweis.

<details>
<summary>trackdisk.device patch (2008-06-10)</summary>

Patch of the `trackdisk.device`, based on Piru's `mkkickwork`, reworked with StingRay and adapted to Kickstart 3.1 by Ratte. Posted in the Amiga.org forum, thread "KickWork", reply #55, 2008-06-10; text unchanged apart from the forum's HTML character codes, which were converted back. / Patch des `trackdisk.device`, beruhend auf Pirus `mkkickwork`, mit StingRay überarbeitet und von Ratte an Kickstart 3.1 angepasst. Gepostet im Amiga.org-Forum, Thread „KickWork“, Beitrag #55, 2008-06-10; Text unverändert, nur die HTML-Zeichencodes des Forums wurden zurückgewandelt.

```asm
; Kickwork 3.1
; ------------
; OS3.1 rework by Ratte
; optimized by StingRay
; based on Piru´s Kickwork1.3

start:
 bsr.b patch  ; Kickwork-Magic ->
 lsr.l #2,d2  ; Org.Code from
 clr.b $60(a0,d2.w) ; $2457d6/$fc57d6
 rts   ; back to OS3.1
patch:
 tst.w $6a(a3)  ; TDU_TRACK
 bne.w end  ; Track 00 ?
 
 cmp.b #$1,$69(a3) ; TDU_SECTOR
 bhi.b end  ; Sector 00 or 01?
 tst.b $69(a3)  ; Check for
 beq.b sector00  ; Sector 00
sector01:
 lea $78(a3),a0  ; TDU_DATA
 move.l (a0),a0  ; BUFFER-POINTER

 lea bb_data(pc),a1
 move.l a0,d0  ; save a0
 lea -$200(a0),a0
 cmpm.l (a1)+,(a0)+
 bne.b end
 cmpm.l (a1)+,(a0)+
 bne.b end
 cmpm.l (a1)+,(a0)+
 bne.b end
 move.l d0,a0  ; restore a0

 move.l a0,a1
 cmp.l #$11114ef9,(A1)+ ; Sector 01 KickHeader ?
 bne.b end  ; If not EXIT
 cmp.l #$00fc00d2,(a1)+ ; Sector 01 KickHeader ?
 bne.b end  ; If not EXIT
 cmp.l #$0000ffff,(a1) ; Sector 01 KickHeader ?
 bne.b end  ; If not EXIT

 moveq #128-1,d0  ; Fill Sector 01
loop1: clr.l (a0)+  ; with
 dbf d0,loop1  ; zeros

 bra.b end  ; leave patch

sector00:
 lea $78(a3),a0  ; TDU_DATA
 move.l (a0),a0  ; BUFFER-POINTER
 move.l a0,a1

 cmp.l #"KICK",(a1)+ ; KICK-Disk ?
 bne.b end  ; If not EXIT
 cmp.l #"WORK",(a1)+ ; KICKWORK-Disk ?
 bne.b end  ; If not EXIT
 tst.l (a1)  ; Triple-Check
 bne.b end  ; If not EXIT

 moveq #$17,d0
 lea bb_data(pc),a1
loop2:
 move.l (a1)+,(a0)+ ; Copy OS2.x Bootblock
 dbf d0,loop2  ; to the buffer

 moveq #$67,d0  ; and fill
loop3:
 clr.l (a0)+  ; the rest
 dbf d0,loop3  ; with zeros
 
end:
 move.l d4,a0  ; Restore A0
 rts

bb_data:    ; OS2.x Bootblock
 dc.l $444f5300
 dc.l $e33d0e73
 dc.l $00000370
 dc.l $43fa003e
 dc.l $70254eae
 dc.l $fdd84a80
 dc.l $670c2240
 dc.l $08e90006
 dc.l $00224eae
 dc.l $fe6243fa
 dc.l $00184eae
 dc.l $ffa04a80
 dc.l $670a2040
 dc.l $20680016
 dc.l $70004e75
 dc.l $70ff4e75
 dc.l $646f732e
 dc.l $6c696272
 dc.l $61727900
 dc.l $65787061
 dc.l $6e73696f
 dc.l $6e2e6c69
 dc.l $62726172
 dc.l $79000000
```

</details>

<details>
<summary>ROM header and reset routine (2008-06-14)</summary>

ROM header and reset routine with memory test, checksum and start of the unpacked Kickstart, by Ratte. Posted in the Amiga.org forum, thread "KickWork", reply #60, 2008-06-14; the decrunch routine was left out in the post (see the dots at the end). Text unchanged apart from the HTML character codes. / ROM-Header und Resetroutine mit Speichertest, Prüfsumme und Start des entpackten Kickstarts, von Ratte. Gepostet im Amiga.org-Forum, Thread „KickWork“, Beitrag #60, 2008-06-14; die Decrunch-Routine wurde im Beitrag weggelassen (siehe die Punkte am Ende). Text unverändert, nur die HTML-Zeichencodes wurden zurückgewandelt.

```asm
 dc.w $1111   ; ROM-Header
 jmp $00fc00d2
 dc.l $0000ffff
 dc.w $0028   ; OS-Version
 dc.w $003f   ; OS-Revision
 dc.w $ffff   ; there is no exec.lib
 dc.w $ffff   ; version/revision
 dc.l $ffffffff
 dc.b 0   ; ROM-Text
 dc.b "AMIGA WOM Operating System              ",0
 dc.b "                      ",0
 dc.b "                      ",0
 dc.b "                    ",0
 dc.b "        ",0
 dc.l $ffffffff
 dc.l $ffffffff
 dc.l $ffffffff
 dc.l $ffffffff
 dc.l $ffffffff
 dc.l $ffffffff
 dc.l $ffffffff
 dc.l $ffffffff
 dc.l $ffffffff
 dc.l $ffffffff
 dc.l $ffffffff
 dc.l $ffffffff
 dc.l $ffffffff
 dc.l $ffffffff
 dc.l $ffffffff
 dc.l $ffffffff
 dc.l $ffff4e70  ; RESET command
code:
 lea.l $400,a7   ; temp.stack
 clr.b $00bfe001  ; against trashed register
 move.b #$03,$00bfe201  ; overlay and power-led
 lea.l $00dff000,a4  ; chipset base address
 move.w #$7fff,d0  ; clear all pattern
 move.w d0,(a4,$009a)  ; disable all interrupts
 move.w d0,(a4,$009c)  ; clear all interrupts
 move.w d0,(a4,$0096)  ; disable all dma
 move.w #$0174,(a4,$0032) ; init ser-port 9600 baud
 move.w #$0200,(a4,$0100) ; init display
 move.w #$0000,(a4,$0110) ; init display
 move.w #$0111,(a4,$0180) ; init display
memtest:
 lea.l $00200000,a0  ; expansionmem-base
 move.l (a0),d1   ; store memory
 move.l #"KICK",(a0)
 cmp.l #"KICK",(a0)
 bne autoconfig
 move.l #"WORK",(a0)
 cmp.l #"WORK",(a0)
 bne autoconfig
 move.l d1,(a0)   ; restore memory
 bra good_hardware
autoconfig:
 move.b #$20,$00e80048  ; activate the
 move.b #$00,$00e8004a  ; first expansion
 move.l (a0),d1   ; store memory
 move.l #"KICK",(a0)
 cmp.l #"KICK",(a0)
 bne bad_hardware
 move.l #"WORK",(a0)
 cmp.l #"WORK",(a0)
 bne bad_hardware
 move.l d1,(a0)   ; restore memory
good_hardware:
 bsr checksum
 not.l d5
 beq ready_to_go
 bsr decrunch
 lea.l $00200000,a0
 bsr checksum
 not.l d5
 beq ready_to_go
bad_hardware:
 move.w #$0f00,(a4,$0180) ; red screen
 moveq #10,d1
 moveq #-1,d0
pled_on:
 bset.b #$0001,$00bfe001 ; power-led on
 dbf d0,pled_on
 lsr #2,d0
pled_off:
 bclr.b #$0001,$00bfe001 ; power-led off
 dbf d0,pled_off
 dbf d1,pled_on
 move.l #$00015000,d0
reset:
 move.w #$0000,(a4,0$180) ; black screen
 subq.l #1,d0
 bgt.b reset
 move.w #$4000,(a4,$009a)
 lea.l $00f80002,a0
 reset
 jmp (a0)   ; restart
ready_to_go:
 jmp $00200002
checksum:
 move.l #524288/4,d1  ; checksumtest for
 moveq #0,d5   ; $200000-$27ffff
checksum_loop:
 add.l (a0)+,d5
 bcc checksum_test
 addq.l #1,d5
checksum_test:
 subq.l #1,d1
 bne  checksum_loop
 rts
decrunch:
.
.
.
```

</details>

<details>
<summary>LZMA decoder for the 68000</summary>

Original Amiga code by Joerg Strohmeyer, rehashed for PhxAss by Doobrey (Jeff Weeks). From the archive of the author, unchanged. / Original-Amiga-Code von Joerg Strohmeyer, für PhxAss überarbeitet von Doobrey (Jeff Weeks). Aus dem Archiv des Autors, unverändert.

```asm
;- LZMADecode_68k.asm
;- Org. Amiga code by Joerg Strohmeyer
;- rehashed from GCC asm into something more useable (works with PhxAss) by Doobrey.

; required temp size = 1846 + (768 << ("-lc" + "-lp"))
;--------------------------------------------------------------------------------
; int LzmaDecodeProperties(CLzmaProperties *propsRes, const unsigned char *propsData,int datasize)(A1,A0,D0)
;-- Changed this to be 68k register args instead of stack based.


LzmaDecodeProperties:
        MOVEQ   #9,D1			; if size of propsdata <9 bytes, exit error 
	CMP.L   D1,D0
	BCS     L72		

	MOVEQ	#0,D0
	MOVE.B	(A0),D0			;32C: 1010
	CMPI.B	#$E0,D0			;32E: 0C0000E0
	BHI.S	L72	   	;332: return error

	;-- get decompressed size..     this is 68000 safe (reads LONG at odd addr, and does little->big endian conversion)
        MOVE.B  8(A0),D1
        LSL	#8,D1
        MOVE.B  7(A0),D1
        LSL.L	#8,D1
	MOVE.B	6(A0),D1
        LSL.L	#8,D1
        MOVE.B	5(A0),D1
        MOVE.L  D1,12(A1)


	LEA	8(A1),A0		;- A0= props->pb
	CLR.L	(A0)			;338: 4290
	CMPI.B	#$2C,D0			;33A: 0C00002C
	BLS.S	L62		;33E: 630C
L63:
	ADDQ.L	#1,(A0)			;340: 5290
	ADD.B	#-45,D0
	CMPI.B	#$2C,D0			;346: 0C00002C
	BHI.S	L63		;34A: 62F4

L62:
	LEA	4(A1),A0		;- A0= props->lp
	CLR.L	(A0)			;350: 4290
	CMPI.B	#$08,D0			;352: 0C000008
	BLS.S	L67		;356: 630C
L68:
	ADDQ.L	#1,(A0)			;358: 5290
	ADD.B	#-9,D0
	CMPI.B	#$08,D0			;35E: 0C000008
	BHI.S	L68		

L67:
	CLR.L	(A1)			;- a1= props->lc
	MOVE.B	D0,3(A1)		

	MOVEQ	#0,D0			;- return LZMA_RESULT_OK
	RTS				

L72:
	MOVEQ	#1,D0			;324: return error..
	RTS				;326: 4E75

	CNOP 0,4		


;--------------------------------------------------------------------------------
;--- This is the main(only) function you need to call.. 68k register args.
; D0= Decrunch( *compresseddata, ULONG compressedsize, APTR uncompressed,APTR temp)(A0,D0,A1,A2)

Decrunch:
	LINK	A5,#-24			;6DC: 4E55FFE8
	MOVEM.L	D2-D5/A2,-(A7)		;6E0: 48E73C20
	MOVE.B	5(A0),D2		;6E4: 14280005
	LSL	#8,D2			;6E8: E14A
	SWAP	D2			;6EA: 4842
	CLR	D2			;6EC: 4242
	MOVEQ	#0,D1			;6EE: 4281
	MOVE.B	6(A0),D1		;6F0: 12280006
	SWAP	D1			;6F4: 4841
	CLR	D1			;6F6: 4241
	OR.L	D2,D1			;6F8: 8282
	MOVEQ	#0,D4			;6FA: 4284
	MOVE.B	7(A0),D4		;6FC: 18280007
	LSL.L	#8,D4			;700: E18C
	OR.L	D1,D4			;702: 8881
	OR.B	8(A0),D4		;704: 88280008
	MOVE.L	D4,D5			;708: 2A04
	CLR	D5			;70A: 4245
	SWAP	D5			;70C: 4845
	LSR	#8,D5			;70E: E04D
	MOVE.L	D4,D1			;710: 2204
	LSR.L	#8,D1			;712: E089
	ANDI.L	#$0000FF00,D1		;714: 02810000FF00
	OR.L	D1,D5			;71A: 8A81
	LSL.L	#8,D4			;71C: E18C
	MOVE.L	D4,D1			;71E: 2204
	ANDI.L	#$00FF0000,D1		;720: 028100FF0000
	OR.L	D1,D5			;726: 8A81
	SWAP	D4			;728: 4844
	CLR	D4			;72A: 4244
	CLR	D2			;72C: 4242
	MOVE.B	(A0),D2			;72E: 1410
	MOVE	D2,D3			;730: 3602
	MULU	#$E38F,D3		;732: C6FCE38F
	CLR	D3			;736: 4243
	SWAP	D3			;738: 4843
	LSR	#3,D3			;73A: E64B
	MOVE	D3,D1			;73C: 3203
	LSL	#3,D1			;73E: E749
	ADD	D3,D1			;740: D243
	SUB	D1,D2			;742: 9441
	CLR.L	-16(A5)			;744: 42ADFFF0
	MOVE.B	D2,-13(A5)		;748: 1B42FFF3
	MOVE	D3,D1			;74C: 3203
	MULU	#$CCCD,D1		;74E: C2FCCCCD
	CLR	D1			;752: 4241
	SWAP	D1			;754: 4841
	LSR	#2,D1			;756: E449
	MOVEQ	#7,D2			;758: 7407
	AND.L	D1,D2			;75A: C481
	MOVE.L	D2,-8(A5)		;75C: 2B42FFF8
	MOVE	D1,D2			;760: 3401
	LSL	#2,D2			;762: E54A
	ADD	D1,D2			;764: D441
	SUB	D2,D3			;766: 9642
	CLR.L	-12(A5)			;768: 42ADFFF4
	MOVE.B	D3,-9(A5)		;76C: 1B43FFF7
	MOVE.L	A2,-4(A5)		;770: 2B4AFFFC
	PEA	-20(A5)			;774: 486DFFEC
	OR.L	D4,D5			;778: 8A84
	MOVE.L	D5,-(A7)		;77A: 2F05
	MOVE.L	A1,-(A7)		;77C: 2F09
	PEA	-24(A5)			;77E: 486DFFE8
	MOVE.L	D0,-(A7)		;782: 2F00
	PEA	13(A0)			;784: 4868000D
	PEA	-16(A5)			;788: 486DFFF0
	BSR	LzmaDecode		;78C: 6100FBE2
	LEA	28(A7),A7		;790: 4FEF001C
	MOVEM.L	-44(A5),D2-D5/A2	;794: 4CED043CFFD4
	UNLK	A5			;79A: 4E5D
	RTS				;79C: 4E75

	CNOP 0,4
;--------------------------------------------------------------------------------
;-- 68000 code for MULU.L
;-- only called once.

Mulsi3:
	MOVEM.L	D2-D6,-(A7)		;79E: 48E73E00
	MOVE.L	24(A7),D5		;7A2: 2A2F0018
	MOVE.L	28(A7),D6		;7A6: 2C2F001C
	MOVE.L	D6,D4			;7AA: 2806
	EOR.L	D5,D4			;7AC: BB84
	ADD.L	D4,D4			;7AE: D884
	SUBX.L	D4,D4			;7B0: 9984
	NEG.L	D4			;7B2: 4484
	TST.L	D5			;7B4: 4A85
	BGE.S	L130		;7B6: 6C02
	NEG.L	D5			;7B8: 4485
L130:
	TST.L	D6			;7BA: 4A86
	BGE.S	L131		;7BC: 6C02
	NEG.L	D6			;7BE: 4486
L131:
	MOVE.L	D5,D0			;7C0: 2005
	MOVE.L	D6,D1			;7C2: 2206
	MOVE.L	D0,D2			;7C4: 2400
	MOVE.L	D1,D3			;7C6: 2601
	SWAP	D2			;7C8: 4842
	SWAP	D3			;7CA: 4843
	MULU	D1,D2			;7CC: C4C1
	MULU	D0,D3			;7CE: C6C0
	MULU	D1,D0			;7D0: C0C1
	ADD	D3,D2			;7D2: D443
	SWAP	D2			;7D4: 4842
	CLR	D2			;7D6: 4242
	ADD.L	D2,D0			;7D8: D082
	TST.L	D4			;7DA: 4A84
	BEQ.S	LAB_0045		;7DC: 6702
	NEG.L	D0			;7DE: 4480
LAB_0045:
	MOVEM.L	(A7)+,D2-D6		;7E0: 4CDF007C
	RTS				;7E4: 4E75

	CNOP 0,4

;--------------------------------------------------------------------------------
RangeDecoderReadByte:
	MOVEA.L	4(A7),A0		;020: 206F0004
	MOVEA.L	(A0),A1			;024: 2250
	CMPA.L	4(A0),A1		;026: B3E80004
	BEQ.S	L3		;02A: 6708
	MOVEQ	#0,D0			;02C: 4280
	MOVE.B	(A1),D0			;02E: 1011
	ADDQ.L	#1,(A0)			;030: 5290
	RTS				;032: 4E75

L3:
	MOVEQ	#1,D0			;034: 7001
	MOVE.L	D0,16(A0)		;036: 21400010
	MOVEQ	#0,D0			;03A: 7000
	NOT.B	D0			;03C: 4600
	RTS				;03E: 4E75
	CNOP 0,4				;040: 4E71

;--------------------------------------------------------------------------------
RangeDecoderInit:
	MOVEM.L	D2/A2-A3,-(A7)		;042: 48E72030
	MOVEA.L	16(A7),A3		;046: 266F0010
	MOVE.L	20(A7),D0		;04A: 202F0014
	MOVE.L	24(A7),D1		;04E: 222F0018
	MOVEA.L	A3,A0			;052: 204B
	MOVE.L	D0,(A0)+		;054: 20C0
	ADD.L	D1,D0			;056: D081
	MOVE.L	D0,(A0)			;058: 2080
	CLR.L	16(A3)			;05A: 42AB0010
	LEA	12(A3),A2		;05E: 45EB000C
	CLR.L	(A2)			;062: 4292
	MOVEQ	#-1,D0			;064: 70FF
	MOVE.L	D0,8(A3)		;066: 27400008
	MOVEQ	#4,D2			;06A: 7404
L9:
	MOVE.L	A3,-(A7)		;06C: 2F0B
	BSR.S	RangeDecoderReadByte		;06E: 61B0
	MOVE.L	(A2),D1			;070: 2212
	LSL.L	#8,D1			;072: E189
	OR.B	D0,D1			;074: 8200
	MOVE.L	D1,(A2)			;076: 2481
	ADDQ.L	#4,A7			;078: 588F
	DBF	D2,L9		;07A: 51CAFFF0
	CLR	D2			;07E: 4242
	SUBQ.L	#1,D2			;080: 5382
	BCC.S	L9		;082: 64E8
	MOVEM.L	(A7)+,D2/A2-A3		;084: 4CDF0C04
	RTS				;088: 4E75
	
	CNOP 0,4
;--------------------------------------------------------------------------------
RangeDecoderDecodeDirectBits:
	MOVEM.L	D2-D6/A2-A3,-(A7)	;08A: 48E73E30
	MOVE.L	32(A7),D6		;08E: 2C2F0020
	MOVEA.L	D6,A3			;092: 2646
	ADDQ.L	#8,A3			;094: 508B
	MOVE.L	(A3),D3			;096: 2613
	MOVEA.L	D6,A0			;098: 2046
	LEA	12(A0),A2		;09A: 45E8000C
	MOVE.L	(A2),D2			;09E: 2412
	MOVEQ	#0,D5			;0A0: 7A00
	MOVE.L	36(A7),D4		;0A2: 282F0024
	BEQ.S	L13		;0A6: 6728
L15:
	LSR.L	#1,D3			;0A8: E28B
	ADD.L	D5,D5			;0AA: DA85
	CMP.L	D2,D3			;0AC: B682
	BHI.S	L16		;0AE: 6206
	SUB.L	D3,D2			;0B0: 9483
	MOVEQ	#1,D0			;0B2: 7001
	OR.L	D0,D5			;0B4: 8A80
L16:
	CMPI.L	#$00FFFFFF,D3		;0B6: 0C8300FFFFFF
	BHI.S	L14		;0BC: 620E
	LSL.L	#8,D3			;0BE: E18B
	MOVE.L	D6,-(A7)		;0C0: 2F06
	BSR	RangeDecoderReadByte		;0C2: 6100FF5C
	LSL.L	#8,D2			;0C6: E18A
	OR.B	D0,D2			;0C8: 8400
	ADDQ.L	#4,A7			;0CA: 588F
L14:
	SUBQ.L	#1,D4			;0CC: 5384
	BNE.S	L15		;0CE: 66D8
L13:
	MOVE.L	D3,(A3)			;0D0: 2683
	MOVE.L	D2,(A2)			;0D2: 2482
	MOVE.L	D5,D0			;0D4: 2005
	MOVEM.L	(A7)+,D2-D6/A2-A3	;0D6: 4CDF0C7C
	RTS				;0DA: 4E75

	CNOP 0,4
;--------------------------------------------------------------------------------

RangeDecoderBitDecode:
	MOVEM.L	D2-D3/A2-A4,-(A7)	;0DC: 48E73038
	MOVEA.L	24(A7),A4		;0E0: 286F0018
	MOVE.L	28(A7),D3		;0E4: 262F001C
	MOVEA.L	D3,A3			;0E8: 2643
	ADDQ.L	#8,A3			;0EA: 508B
	MOVE.L	(A3),D2			;0EC: 2413
	MOVE.L	D2,D0			;0EE: 2002
	MOVEQ	#11,D1			;0F0: 720B
	LSR.L	D1,D0			;0F2: E2A8
	MOVEQ	#0,D1			;0F4: 4281
	MOVE	(A4),D1			;0F6: 3214
	MOVE.L	D1,-(A7)		;0F8: 2F01
	MOVE.L	D0,-(A7)		;0FA: 2F00
	BSR	Mulsi3		;0FC: 610006A0
	ADDQ.L	#8,A7			;100: 508F
	MOVEA.L	D3,A0			;102: 2043
	LEA	12(A0),A2		;104: 45E8000C
	CMP.L	(A2),D0			;108: B092
	BLS.S	L20		;10A: 6336
	MOVE.L	D0,(A3)			;10C: 2680
	MOVEQ	#0,D0			;10E: 4280
	MOVE	(A4),D0			;110: 3014
	MOVE.L	#$00000800,D1		;112: 223C00000800
	SUB.L	D0,D1			;118: 9280
	MOVE.L	D1,D0			;11A: 2001
	ASR.L	#5,D0			;11C: EA80
	ADD	D0,(A4)			;11E: D154
	CMPI.L	#$00FFFFFF,(A3)		;120: 0C9300FFFFFF
	BHI.S	L21		;126: 6216
	MOVE.L	D3,-(A7)		;128: 2F03
	BSR	RangeDecoderReadByte		;12A: 6100FEF4
	MOVE.L	(A2),D1			;12E: 2212
	LSL.L	#8,D1			;130: E189
	OR.B	D0,D1			;132: 8200
	MOVE.L	D1,(A2)			;134: 2481
	MOVE.L	(A3),D0			;136: 2013
	LSL.L	#8,D0			;138: E188
	MOVE.L	D0,(A3)			;13A: 2680
	ADDQ.L	#4,A7			;13C: 588F
L21:
	MOVEQ	#0,D0			;13E: 7000
	BRA.S	L24		;140: 6030

L20:
	SUB.L	D0,D2			;142: 9480
	MOVE.L	D2,(A3)			;144: 2682
	SUB.L	D0,(A2)			;146: 9192
	MOVE	(A4),D1			;148: 3214
	MOVE	D1,D0			;14A: 3001
	LSR	#5,D0			;14C: EA48
	SUB	D0,D1			;14E: 9240
	MOVE	D1,(A4)			;150: 3881
	CMPI.L	#$00FFFFFF,(A3)		;152: 0C9300FFFFFF
	BHI.S	L23		;158: 6216
	MOVE.L	D3,-(A7)		;15A: 2F03
	BSR	RangeDecoderReadByte		;15C: 6100FEC2
	MOVE.L	(A2),D1			;160: 2212
	LSL.L	#8,D1			;162: E189
	OR.B	D0,D1			;164: 8200
	MOVE.L	D1,(A2)			;166: 2481
	MOVE.L	(A3),D0			;168: 2013
	LSL.L	#8,D0			;16A: E188
	MOVE.L	D0,(A3)			;16C: 2680
	ADDQ.L	#4,A7			;16E: 588F
L23:
	MOVEQ	#1,D0			;170: 7001
L24:
	MOVEM.L	(A7)+,D2-D3/A2-A4	;172: 4CDF1C0C
	RTS				;176: 4E75
	CNOP 0,4
;--------------------------------------------------------------------------------
RangeDecoderBitTreeDecode:
	MOVEM.L	D2-D5/A2,-(A7)		;178: 48E73C20
	MOVEA.L	24(A7),A2		;17C: 246F0018
	MOVE.L	28(A7),D4		;180: 282F001C
	MOVE.L	32(A7),D5		;184: 2A2F0020
	MOVEQ	#1,D2			;188: 7401
	MOVE.L	D4,D3			;18A: 2604
	BEQ.S	L27		;18C: 6714
L29:
	MOVE.L	D5,-(A7)		;18E: 2F05
	ADD.L	D2,D2			;190: D482
	PEA	0(A2,D2.L)		;192: 48722800
	BSR	RangeDecoderBitDecode		;196: 6100FF44
	ADD.L	D0,D2			;19A: D480
	ADDQ.L	#8,A7			;19C: 508F
	SUBQ.L	#1,D3			;19E: 5383
	BNE.S	L29		;1A0: 66EC
L27:
	MOVEQ	#1,D0			;1A2: 7001
	LSL.L	D4,D0			;1A4: E9A8
	SUB.L	D0,D2			;1A6: 9480
	MOVE.L	D2,D0			;1A8: 2002
	MOVEM.L	(A7)+,D2-D5/A2		;1AA: 4CDF043C
	RTS				;1AE: 4E75

	CNOP 0,4
;--------------------------------------------------------------------------------
RangeDecoderReverseBitTreeDecode:
	MOVEM.L	D2-D6/A2,-(A7)		;1B0: 48E73E20
	MOVEA.L	28(A7),A2		;1B4: 246F001C
	MOVE.L	32(A7),D5		;1B8: 2A2F0020
	MOVE.L	36(A7),D6		;1BC: 2C2F0024
	MOVEQ	#1,D2			;1C0: 7401
	MOVEQ	#0,D4			;1C2: 7800
	MOVEQ	#0,D3			;1C4: 7600
	CMP.L	D4,D5			;1C6: BA84
	BLE.S	L33		;1C8: 6F1A
L35:
	MOVE.L	D6,-(A7)		;1CA: 2F06
	ADD.L	D2,D2			;1CC: D482
	PEA	0(A2,D2.L)		;1CE: 48722800
	BSR	RangeDecoderBitDecode		;1D2: 6100FF08
	ADD.L	D0,D2			;1D6: D480
	LSL.L	D3,D0			;1D8: E7A8
	OR.L	D0,D4			;1DA: 8880
	ADDQ.L	#8,A7			;1DC: 508F
	ADDQ.L	#1,D3			;1DE: 5283
	CMP.L	D3,D5			;1E0: BA83
	BGT.S	L35		;1E2: 6EE6
L33:
	MOVE.L	D4,D0			;1E4: 2004
	MOVEM.L	(A7)+,D2-D6/A2		;1E6: 4CDF047C
	RTS				;1EA: 4E75
	
	CNOP 0,4
;--------------------------------------------------------------------------------
LzmaLiteralDecode:
	MOVEM.L	D2-D3/A2,-(A7)		;1EC: 48E73020
	MOVEA.L	16(A7),A2		;1F0: 246F0010
	MOVE.L	20(A7),D3		;1F4: 262F0014
	MOVEQ	#1,D0			;1F8: 7001
L41:
	MOVE.L	D3,-(A7)		;1FA: 2F03
	MOVE.L	D0,D2			;1FC: 2400
	ADD.L	D0,D2			;1FE: D480
	PEA	0(A2,D2.L)		;200: 48722800
	BSR	RangeDecoderBitDecode		;204: 6100FED6
	OR.L	D2,D0			;208: 8082
	ADDQ.L	#8,A7			;20A: 508F
	CMPI.L	#$000000FF,D0		;20C: 0C80000000FF
	BLE.S	L41		;212: 6FE6
	ANDI.L	#$000000FF,D0		;214: 0280000000FF
	MOVEM.L	(A7)+,D2-D3/A2		;21A: 4CDF040C
	RTS				;21E: 4E75

	CNOP 0,4
;--------------------------------------------------------------------------------
;-- takes args off the stack !
LzmaLiteralDecodeMatch:
	MOVEM.L	D2-D5/A2-A3,-(A7)	;220: 48E73C30
	MOVEA.L	28(A7),A3		;224: 266F001C
	MOVE.L	32(A7),D5		;228: 2A2F0020
	MOVE.B	39(A7),D4		;22C: 182F0027
	MOVEQ	#1,D3			;230: 7601
L51:
	MOVE.B	D4,D2			;232: 1404
	LSR.B	#7,D2			;234: EE0A
	MOVEQ	#1,D0			;236: 7001
	AND.L	D0,D2			;238: C480
	LSL.B	#1,D4			;23A: E30C
	MOVE.L	D5,-(A7)		;23C: 2F05
	MOVE.L	D2,D0			;23E: 2002
	MOVEQ	#9,D1			;240: 7209
	LSL.L	D1,D0			;242: E3A8
	ADDI.L	#$00000200,D0		;244: 068000000200
	LEA	0(A3,D0.L),A1		;24A: 43F30800
	MOVEA.L	D3,A0			;24E: 2043
	ADDA.L	D3,A0			;250: D1C3
	PEA	0(A0,A1.L)		;252: 48709800
	;-LEA	EXT_0000,A2		;256: 45F9000000BC ;-- WHAT IS THIS??
	;-JSR	(A2)			;25C: 4E92
	BSR	RangeDecoderBitDecode

	ADD.L	D3,D3			;25E: D683
	OR.L	D0,D3			;260: 8680
	ADDQ.L	#8,A7			;262: 508F
	CMP.L	D2,D0			;264: B082
	BEQ.S	L45		;266: 6724
	CMPI.L	#$000000FF,D3		;268: 0C83000000FF
	BGT.S	L44		;26E: 6E24
L49:
	MOVE.L	D5,-(A7)		;270: 2F05
	MOVE.L	D3,D2			;272: 2403
	ADD.L	D3,D2			;274: D483
	PEA	0(A3,D2.L)		;276: 48732800
	;-JSR	(A2)			;27A: 4E92
	BSR	RangeDecoderBitDecode

	MOVE.L	D2,D3			;27C: 2602
	OR.L	D0,D3			;27E: 8680
	ADDQ.L	#8,A7			;280: 508F
	CMPI.L	#$000000FF,D3		;282: 0C83000000FF
	BLE.S	L49		;288: 6FE6
	BRA.S	L44		;28A: 6008

L45:
	CMPI.L	#$000000FF,D3		;28C: 0C83000000FF
	BLE.S	L51		;292: 6F9E
L44:
	MOVEQ	#0,D0			;294: 4280
	MOVE.B	D3,D0			;296: 1003
	MOVEM.L	(A7)+,D2-D5/A2-A3	;298: 4CDF0C3C
	RTS				;29C: 4E75

	CNOP 0,4
;--------------------------------------------------------------------------------
LzmaLenDecode:
	MOVEM.L	D2-D3/A2-A3,-(A7)	;29E: 48E73030
	MOVEA.L	20(A7),A2		;2A2: 246F0014
	MOVE.L	24(A7),D3		;2A6: 262F0018
	MOVE.L	28(A7),D2		;2AA: 242F001C
	MOVE.L	D3,-(A7)		;2AE: 2F03
	MOVE.L	A2,-(A7)		;2B0: 2F0A
	;-LEA	EXT_0000,A3		;2B2: 47F9000000BC
	;-JSR	(A3)			;2B8: 4E93
	BSR	RangeDecoderBitDecode

	ADDQ.L	#8,A7			;2BA: 508F
	TST.L	D0			;2BC: 4A80
	BNE.S	L53		;2BE: 6612
	MOVE.L	D3,-(A7)		;2C0: 2F03
	PEA	3.W			;2C2: 48780003
	LSL.L	#4,D2			;2C6: E98A
	PEA	4(A2,D2.L)		;2C8: 48722804
	BSR	RangeDecoderBitTreeDecode		;2CC: 6100FEAA
	BRA.S	L56		;2D0: 603C

L53:
	MOVE.L	D3,-(A7)		;2D2: 2F03
	PEA	2(A2)			;2D4: 486A0002
	;-JSR	(A3)			;2D8: 4E93
	BSR	RangeDecoderBitDecode

	ADDQ.L	#8,A7			;2DA: 508F
	TST.L	D0			;2DC: 4A80
	BNE.S	L54		;2DE: 661C
	MOVE.L	D3,-(A7)		;2E0: 2F03
	PEA	3.W			;2E2: 48780003
	LSL.L	#4,D2			;2E6: E98A
	MOVE.L	D2,D0			;2E8: 2002
	ADDI.L	#$00000104,D0		;2EA: 068000000104
	PEA	0(A2,D0.L)		;2F0: 48720800
	BSR	RangeDecoderBitTreeDecode		;2F4: 6100FE82
	ADDQ.L	#8,D0			;2F8: 5080
	BRA.S	L56		;2FA: 6012

L54:
	MOVE.L	D3,-(A7)		;2FC: 2F03
	PEA	8.W			;2FE: 48780008
	PEA	516(A2)			;302: 486A0204
	BSR	RangeDecoderBitTreeDecode		;306: 6100FE70
	MOVEQ	#16,D1			;30A: 7210
	ADD.L	D1,D0			;30C: D081
L56:
	LEA	12(A7),A7		;30E: 4FEF000C
	MOVEM.L	(A7)+,D2-D3/A2-A3	;312: 4CDF0C0C
	RTS				;316: 4E75

	CNOP 0,4
;--------------------------------------------------------------------------------
LzmaDecode:
	LINK	A5,#-48			;370: 4E55FFD0
	MOVEM.L	D2-D7/A2-A4/A6,-(A7)	;374: 48E73F3A
	MOVEA.L	8(A5),A0		;378: 206D0008
	MOVEA.L	12(A0),A3		;37C: 2668000C
	MOVEQ	#0,D7			;380: 7E00
	CLR.B	D2			;382: 4202
	MOVEQ	#1,D1			;384: 7201
	MOVE.L	D1,D0			;386: 2001
	MOVE.L	8(A0),D3		;388: 26280008
	LSL.L	D3,D0			;38C: E7A8
	SUBQ.L	#1,D0			;38E: 5380
	MOVE.L	D0,-24(A5)		;390: 2B40FFE8
	LEA	4(A0),A1		;394: 43E80004
	MOVE.L	(A1),D6			;398: 2C11
	LSL.L	D6,D1			;39A: EDA9
	SUBQ.L	#1,D1			;39C: 5381
	MOVE.L	D1,-28(A5)		;39E: 2B41FFE4
	MOVE.L	(A0),-32(A5)		;3A2: 2B50FFE0
	CLR.L	-48(A5)			;3A6: 42ADFFD0
	MOVEQ	#1,D5			;3AA: 7A01
	MOVE.L	D5,-36(A5)		;3AC: 2B45FFDC
	MOVE.L	D5,-40(A5)		;3B0: 2B45FFD8
	MOVE.L	D5,-44(A5)		;3B4: 2B45FFD4
	MOVEA.L	20(A5),A0		;3B8: 206D0014
	CLR.L	(A0)			;3BC: 4290
	MOVEA.L	32(A5),A0		;3BE: 206D0020
	CLR.L	(A0)			;3C2: 4290
	MOVE.L	-32(A5),D1		;3C4: 222DFFE0
	ADD.L	(A1),D1			;3C8: D291
	MOVE.L	#$00000300,D0		;3CA: 203C00000300
	LSL.L	D1,D0			;3D0: E3A8
	ADDI.L	#$00000736,D0		;3D2: 068000000736
	MOVEQ	#0,D1			;3D8: 7200
	CMP.L	D7,D0			;3DA: B087
	BLS.S	L75		;3DC: 630C
	MOVEA.L	A3,A0			;3DE: 204B
L77:
	MOVE	#$0400,(A0)+		;3E0: 30FC0400
	ADDQ.L	#1,D1			;3E4: 5281
	CMP.L	D1,D0			;3E6: B081
	BHI.S	L77		;3E8: 62F6
L75:
	MOVE.L	16(A5),-(A7)		;3EA: 2F2D0010
	MOVE.L	12(A5),-(A7)		;3EE: 2F2D000C
	PEA	-20(A5)			;3F2: 486DFFEC
	BSR	RangeDecoderInit		;3F6: 6100FC4A
	LEA	12(A7),A7		;3FA: 4FEF000C
	TST.L	-4(A5)			;3FE: 4AADFFFC
	BEQ.S	L79		;402: 6706
L126:
	MOVEQ	#1,D0			;404: 7001
	BRA	L121		;406: 600002CA

L79:
	CMP.L	28(A5),D7		;40A: BEAD001C
	BCC	L81		;40E: 640002AC
	MOVEA.L	24(A5),A6		;412: 2C6D0018
	ADDA.L	D7,A6			;416: DDC7
L82:
	MOVE.L	D7,D6			;418: 2C07
	AND.L	-24(A5),D6		;41A: CCADFFE8
	TST.L	-4(A5)			;41E: 4AADFFFC
	BNE.S	L126		;422: 66E0
	MOVEQ	#-20,D3			;424: 76EC
	ADD.L	A5,D3			;426: D68D
	MOVE.L	D3,-(A7)		;428: 2F03
	MOVE.L	-48(A5),D4		;42A: 282DFFD0
	LSL.L	#5,D4			;42E: EB8C
	LEA	0(A3,D4.L),A0		;430: 41F34800
	MOVEA.L	D6,A4			;434: 2846
	ADDA.L	D6,A4			;436: D9C6
	PEA	0(A4,A0.L)		;438: 48748800
	;-LEA	EXT_0000,A2		;43C: 45F9000000BC
	;-JSR	(A2)			;442: 4E92
	BSR	RangeDecoderBitDecode

	ADDQ.L	#8,A7			;444: 508F
	TST.L	D0			;446: 4A80
	BNE	L84		;448: 66000094
	MOVE.L	D7,D1			;44C: 2207
	AND.L	-28(A5),D1		;44E: C2ADFFE4
	MOVE.L	-32(A5),D0		;452: 202DFFE0
	LSL.L	D0,D1			;456: E1A9
	MOVEQ	#0,D0			;458: 4280
	MOVE.B	D2,D0			;45A: 1002
	MOVEQ	#8,D2			;45C: 7408
	SUB.L	-32(A5),D2		;45E: 94ADFFE0
	ASR.L	D2,D0			;462: E4A0
	ADD.L	D0,D1			;464: D280
	MOVE.L	D1,D0			;466: 2001
	ADD.L	D0,D0			;468: D080
	ADD.L	D1,D0			;46A: D081
	MOVEQ	#9,D1			;46C: 7209
	LSL.L	D1,D0			;46E: E3A8
	ADDI.L	#$00000E6C,D0		;470: 068000000E6C
	MOVE.L	A3,D1			;476: 220B
	ADD.L	D0,D1			;478: D280
	MOVEQ	#6,D6			;47A: 7C06
	CMP.L	-48(A5),D6		;47C: BCADFFD0
	BGE.S	L85		;480: 6C24
	MOVE.L	D7,D0			;482: 2007
	SUB.L	D5,D0			;484: 9085
	MOVEA.L	24(A5),A0		;486: 206D0018
	MOVE.B	0(A0,D0.L),D0		;48A: 10300800
	ANDI.L	#$000000FF,D0		;48E: 0280000000FF
	MOVE.L	D0,-(A7)		;494: 2F00
	MOVE.L	D3,-(A7)		;496: 2F03
	MOVE.L	D1,-(A7)		;498: 2F01
	BSR	LzmaLiteralDecodeMatch		;49A: 6100FD84
	MOVE.B	D0,D2			;49E: 1400
	LEA	12(A7),A7		;4A0: 4FEF000C
	BRA.S	L86		;4A4: 600C

L85:
	MOVE.L	D3,-(A7)		;4A6: 2F03
	MOVE.L	D1,-(A7)		;4A8: 2F01
	BSR	LzmaLiteralDecode		;4AA: 6100FD40
	MOVE.B	D0,D2			;4AE: 1400
	ADDQ.L	#8,A7			;4B0: 508F
L86:
	MOVE.B	D2,(A6)+		;4B2: 1CC2
	ADDQ.L	#1,D7			;4B4: 5287
	MOVEQ	#3,D0			;4B6: 7003
	CMP.L	-48(A5),D0		;4B8: B0ADFFD0
	BLT.S	L87		;4BC: 6D08
	CLR.L	-48(A5)			;4BE: 42ADFFD0
	BRA	L80		;4C2: 600001F0

L87:
	MOVEQ	#9,D1			;4C6: 7209
	CMP.L	-48(A5),D1		;4C8: B2ADFFD0
	BLT.S	L89		;4CC: 6D08
	SUBQ.L	#3,-48(A5)		;4CE: 57ADFFD0
	BRA	L80		;4D2: 600001E0

L89:
	SUBQ.L	#6,-48(A5)		;4D6: 5DADFFD0
	BRA	L80		;4DA: 600001D8

L84:
	MOVE.L	D3,-(A7)		;4DE: 2F03
	MOVE.L	-48(A5),D2		;4E0: 242DFFD0
	ADD.L	D2,D2			;4E4: D482
	MOVE.L	D2,D0			;4E6: 2002
	ADDI.L	#$00000180,D0		;4E8: 068000000180
	PEA	0(A3,D0.L)		;4EE: 48730800
	;-JSR	(A2)			;4F2: 4E92
	BSR	RangeDecoderBitDecode

	ADDQ.L	#8,A7			;4F4: 508F
	MOVEQ	#1,D1			;4F6: 7201
	CMP.L	D0,D1			;4F8: B280
	BNE	L92		;4FA: 660000CC
	MOVE.L	D3,-(A7)		;4FE: 2F03
	MOVE.L	D2,D0			;500: 2002
	ADDI.L	#$00000198,D0		;502: 068000000198
	PEA	0(A3,D0.L)		;508: 48730800
	;-JSR	(A2)			;50C: 4E92
	BSR	RangeDecoderBitDecode

	ADDQ.L	#8,A7			;50E: 508F
	TST.L	D0			;510: 4A80
	BNE.S	L93		;512: 6642
	MOVE.L	D3,-(A7)		;514: 2F03
	MOVEA.L	D4,A0			;516: 2044
	LEA	480(A0),A0		;518: 41E801E0
	LEA	0(A3,A0.L),A0		;51C: 41F38800
	PEA	0(A4,A0.L)		;520: 48748800
	;-JSR	(A2)			;524: 4E92
	BSR	RangeDecoderBitDecode

	ADDQ.L	#8,A7			;526: 508F
	TST.L	D0			;528: 4A80
	BNE.S	L98		;52A: 6676
	TST.L	D7			;52C: 4A87
	BEQ	L126		;52E: 6700FED4
	MOVEQ	#11,D0			;532: 700B
	MOVEQ	#6,D3			;534: 7606
	CMP.L	-48(A5),D3		;536: B6ADFFD0
	BLT.S	L96		;53A: 6D02
	MOVEQ	#9,D0			;53C: 7009
L96:
	MOVE.L	D0,-48(A5)		;53E: 2B40FFD0
	MOVE.L	D7,D0			;542: 2007
	SUB.L	D5,D0			;544: 9085
	MOVEA.L	24(A5),A0		;546: 206D0018
	MOVE.B	0(A0,D0.L),D2		;54A: 14300800
	MOVE.B	D2,(A6)+		;54E: 1CC2
	ADDQ.L	#1,D7			;550: 5287
	BRA	L80		;552: 60000160

L93:
	MOVE.L	D3,-(A7)		;556: 2F03
	MOVE.L	D2,D0			;558: 2002
	ADDI.L	#$000001B0,D0		;55A: 0680000001B0
	PEA	0(A3,D0.L)		;560: 48730800
	;-JSR	(A2)			;564: 4E92
	BSR	RangeDecoderBitDecode

	ADDQ.L	#8,A7			;566: 508F
	TST.L	D0			;568: 4A80
	BNE.S	L99		;56A: 6606
	MOVE.L	-36(A5),D1		;56C: 222DFFDC
	BRA.S	L100		;570: 602A

L99:
	MOVE.L	D3,-(A7)		;572: 2F03
	MOVE.L	D2,D0			;574: 2002
	ADDI.L	#$000001C8,D0		;576: 0680000001C8
	PEA	0(A3,D0.L)		;57C: 48730800
	;-JSR	(A2)			;580: 4E92
	BSR	RangeDecoderBitDecode

	ADDQ.L	#8,A7			;582: 508F
	MOVE.L	-40(A5),D1		;584: 222DFFD8
	TST.L	D0			;588: 4A80
	BEQ.S	L102		;58A: 670A
	MOVE.L	-44(A5),D1		;58C: 222DFFD4
	MOVE.L	-40(A5),-44(A5)		;590: 2B6DFFD8FFD4
L102:
	MOVE.L	-36(A5),-40(A5)		;596: 2B6DFFDCFFD8
L100:
	MOVE.L	D5,-36(A5)		;59C: 2B45FFDC
	MOVE.L	D1,D5			;5A0: 2A01
L98:
	MOVE.L	D6,-(A7)		;5A2: 2F06
	MOVE.L	D3,-(A7)		;5A4: 2F03
	PEA	2664(A3)		;5A6: 486B0A68
	BSR	LzmaLenDecode		;5AA: 6100FCF2
	MOVE.L	D0,D4			;5AE: 2800
	LEA	12(A7),A7		;5B0: 4FEF000C
	MOVEQ	#11,D0			;5B4: 700B
	MOVEQ	#6,D1			;5B6: 7206
	CMP.L	-48(A5),D1		;5B8: B2ADFFD0
	BLT.S	L103		;5BC: 6D02
	MOVEQ	#8,D0			;5BE: 7008
L103:
	MOVE.L	D0,-48(A5)		;5C0: 2B40FFD0
	BRA	L105		;5C4: 600000C2

L92:
	MOVE.L	-40(A5),-44(A5)		;5C8: 2B6DFFD8FFD4
	MOVE.L	-36(A5),-40(A5)		;5CE: 2B6DFFDCFFD8
	MOVE.L	D5,-36(A5)		;5D4: 2B45FFDC
	MOVEQ	#10,D0			;5D8: 700A
	MOVEQ	#6,D1			;5DA: 7206
	CMP.L	-48(A5),D1		;5DC: B2ADFFD0
	BLT.S	L106		;5E0: 6D02
	MOVEQ	#7,D0			;5E2: 7007
L106:
	MOVE.L	D0,-48(A5)		;5E4: 2B40FFD0
	MOVE.L	D6,-(A7)		;5E8: 2F06
	MOVE.L	D3,-(A7)		;5EA: 2F03
	PEA	1636(A3)		;5EC: 486B0664
	BSR	LzmaLenDecode		;5F0: 6100FCAC
	MOVE.L	D0,D4			;5F4: 2800
	MOVE.L	D3,-(A7)		;5F6: 2F03
	PEA	6.W			;5F8: 48780006
	MOVEQ	#3,D6			;5FC: 7C03
	CMP.L	D4,D6			;5FE: BC84
	BGE.S	L108		;600: 6C02
	MOVEQ	#3,D0			;602: 7003
L108:
	LSL.L	#7,D0			;604: EF88
	ADDI.L	#$00000360,D0		;606: 068000000360
	PEA	0(A3,D0.L)		;60C: 48730800
	BSR	RangeDecoderBitTreeDecode		;610: 6100FB66
	LEA	24(A7),A7		;614: 4FEF0018
	MOVEQ	#3,D1			;618: 7203
	CMP.L	D0,D1			;61A: B280
	BGE.S	L109		;61C: 6C64
	MOVE.L	D0,D1			;61E: 2200
	ASR.L	#1,D1			;620: E281
	MOVE.L	D1,D2			;622: 2401
	SUBQ.L	#1,D2			;624: 5382
	MOVE.L	D0,D5			;626: 2A00
	MOVEQ	#1,D6			;628: 7C01
	AND.L	D6,D5			;62A: CA86
	MOVEQ	#2,D6			;62C: 7C02
	OR.L	D6,D5			;62E: 8A86
	LSL.L	D2,D5			;630: E5AD
	MOVEQ	#13,D6			;632: 7C0D
	CMP.L	D0,D6			;634: BC80
	BLT.S	L110		;636: 6D24
	MOVE.L	D3,-(A7)		;638: 2F03
	MOVE.L	D2,-(A7)		;63A: 2F02
	MOVEA.L	D5,A0			;63C: 2045
	ADDA.L	D5,A0			;63E: D1C5
	LEA	1376(A0),A0		;640: 41E80560
	LEA	0(A3,A0.L),A0		;644: 41F38800
	ADD.L	D0,D0			;648: D080
	SUBA.L	D0,A0			;64A: 91C0
	PEA	-2(A0)			;64C: 4868FFFE
	BSR	RangeDecoderReverseBitTreeDecode		;650: 6100FB5E
	ADD.L	D0,D5			;654: DA80
	LEA	12(A7),A7		;656: 4FEF000C
	BRA.S	L112		;65A: 6028

L110:
	MOVEA.L	D1,A0			;65C: 2041
	PEA	-5(A0)			;65E: 4868FFFB
	MOVE.L	D3,-(A7)		;662: 2F03
	BSR	RangeDecoderDecodeDirectBits		;664: 6100FA24
	LSL.L	#4,D0			;668: E988
	ADD.L	D0,D5			;66A: DA80
	MOVE.L	D3,-(A7)		;66C: 2F03
	PEA	4.W			;66E: 48780004
	PEA	1604(A3)		;672: 486B0644
	BSR	RangeDecoderReverseBitTreeDecode		;676: 6100FB38
	ADD.L	D0,D5			;67A: DA80
	LEA	20(A7),A7		;67C: 4FEF0014
	BRA.S	L112		;680: 6002

L109:
	MOVE.L	D0,D5			;682: 2A00
L112:
	ADDQ.L	#1,D5			;684: 5285
	BEQ.S	L81		;686: 6734
L105:
	ADDQ.L	#2,D4			;688: 5484
	CMP.L	D5,D7			;68A: BE85
	BCS	L126		;68C: 6500FD76
	MOVEA.L	24(A5),A1		;690: 226D0018
	ADDA.L	D7,A1			;694: D3C7
	MOVE.L	24(A5),D0		;696: 202D0018
	SUB.L	D5,D0			;69A: 9085
	MOVEA.L	D7,A0			;69C: 2047
	ADDA.L	D0,A0			;69E: D1C0
L118:
	MOVE.B	(A0)+,D2		;6A0: 1418
	SUBQ.L	#1,D4			;6A2: 5384
	MOVE.B	D2,(A1)+		;6A4: 12C2
	ADDQ.L	#1,A6			;6A6: 528E
	ADDQ.L	#1,D7			;6A8: 5287
	TST.L	D4			;6AA: 4A84
	BEQ.S	L80		;6AC: 6706
	CMP.L	28(A5),D7		;6AE: BEAD001C
	BCS.S	L118		;6B2: 65EC
L80:
	CMP.L	28(A5),D7		;6B4: BEAD001C
	BCS	L82		;6B8: 6500FD5E
L81:
	MOVE.L	-20(A5),D0		;6BC: 202DFFEC
	SUB.L	12(A5),D0		;6C0: 90AD000C
	MOVEA.L	20(A5),A0		;6C4: 206D0014
	MOVE.L	D0,(A0)			;6C8: 2080
	MOVEA.L	32(A5),A0		;6CA: 206D0020
	MOVE.L	D7,(A0)			;6CE: 2087
	MOVEQ	#0,D0			;6D0: 7000
L121:
	MOVEM.L	-88(A5),D2-D7/A2-A4/A6	;6D2: 4CED5CFCFFA8
	UNLK	A5			;6D8: 4E5D
	RTS				;6DA: 4E75

	CNOP 0,4
;--------------------------------------------------------------------------------
```

</details>

---

## References / Quellen

- A1K forum, announcement thread "…ich sitze hier und rubbel mir einen… YEAH!!!", 2008-05-26 to 2008-06-16: 

<https://www.a1k.org/forum/index.php?threads/10963/>

- YouTube, video "A1000 KICKWORK 3.1": 

<https://www.youtube.com/watch?v=GSl5rkeleRQ> (link provided by the author, not checked)

- Amiga.org forum, thread "KickWork", replies #1 to #68 on 5 pages, 2007-11-27 to 2012-09-01 (Wayback Machine snapshot of page 4 of 2019-09-16): 

<https://web.archive.org/web/20190916225144/https://forum.amiga.org/index.php?topic=32883.45> (all five pages read from copies saved by the author; link not checked)

- Source of `mkkickwork` by Piru: 

<https://sintonen.fi/src/mkkickwork/> (link provided by the author, not checked)

*Die Links wurden nicht geprüft; die Forenthreads wurden aus den vom Autor gespeicherten Seiten gelesen (alle Threads vollständig). / The links were not checked; the forum threads were read from the pages saved by the author (all threads complete).*

---

## Notes / Hinweise

**EN:** Thanks to Piru, whose `mkkickwork` and `trackdisk.device` patch my rework is based on, to Rudolph R. Loew for the original KickWork, and to everyone who tested and helped: StingRay (size-optimised version of the `trackdisk.device` patch and advice on the 68000 code), Joerg Strohmeyer (port of LZMA to the Amiga), Doobrey, that is Jeff Weeks (research and rework of the LZMA decoder for the PhxAss assembler), Evillord68 (first external test, also with a 68010 CPU), Amiga_4000 and boing4000 (R.I.P.) (tests), and ville9 and M-Hansen (ideas for faster unpacking).

**DE:** Dank an Piru, dessen `mkkickwork` und `trackdisk.device`-Patch die Grundlage meiner Überarbeitung sind, an Rudolph R. Loew für das ursprüngliche KickWork und an alle, die getestet und geholfen haben: StingRay (größenoptimierte Version des `trackdisk.device`-Patches und Hinweise zum 68000-Code), Joerg Strohmeyer (Portierung von LZMA auf den Amiga), Doobrey, das heißt Jeff Weeks (Recherche und Überarbeitung des LZMA-Decoders für den Assembler PhxAss), Evillord68 (erster externer Test, auch mit 68010-CPU), Amiga_4000 und boing4000 (R.I.P.) (Tests) sowie ville9 und M-Hansen (Ideen für schnelleres Entpacken).
