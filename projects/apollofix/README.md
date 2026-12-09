# Apollo Fix / Startup tool that puts the 68040/68060 library into mainboard Fast RAM

> **EN:** Apollo Fix is a tiny startup tool for Amiga 3000 and 4000 systems with mainboard Fast RAM and an Apollo accelerator. It makes the 68040/68060 library land in the mainboard Fast RAM, which makes the system considerably more stable, especially after a soft reset.
>
> **DE:** Apollo Fix ist ein winziges Startup-Tool für Amiga 3000 und 4000 mit Mainboard-FastMem und einer Apollo-Turbokarte. Es sorgt dafür, dass die 68040/68060-Library im Mainboard-FastMem landet, und macht das System dadurch deutlich stabiler, besonders beim Soft-Reset.

## Release Information / Eckdaten

| | |
|---|---|
| **Project start / Projektbeginn** | 2013-05 (HowTo of 2013-05-09 / HowTo vom 2013-05-09) |
| **First release / Erste Veröffentlichung** | 2013-05-26 (A1K forum, version 1.0) |
| **Latest version / Aktuelle Version** | 1.2 (2014-04-05) |
| **Platform / Plattform** | Amiga 3000/4000 with mainboard Fast RAM and an Apollo accelerator (68040/68060) / Amiga 3000/4000 mit Mainboard-FastMem und Apollo-Turbokarte (68040/68060) |
| **Type / Art** | Software (small startup tool, 68k assembler) / Software (kleines Startup-Tool, 68k-Assembler) |
| **Status** | Completed / Abgeschlossen |
| **Distribution / Verbreitung** | Version 1.0 binary: A1K forum (attachment to the project thread); source code of 1.0 and 1.2 on this page / Binary von Version 1.0: A1K-Forum (Anhang im Projektthread); Quelltext von 1.0 und 1.2 auf dieser Seite |
| **License / Lizenz** | Free (tool and source code) / Frei (Tool und Quelltext) |
| **Related projects / Verwandte Projekte** [Apollo 4060 Overclocking](../apollo4060oc/) · [Apollo Voltage Regulator](../apollovoltageregulator/) · [Thermal Mod](../thermalmod/) |

---

## English

### Overview

Apollo Fix is a very small tool for Amiga 3000 and 4000 systems that have mainboard Fast RAM and an Apollo accelerator. You call it once in the Startup-Sequence, before SetPatch. It makes sure that the 68040 or 68060 library is loaded into the mainboard Fast RAM. This gives considerably more stable operation, especially in the soft-reset behaviour of Apollo systems. It is a pure software fix: nothing on the hardware is changed.

### Why it was made

In Big Box Amigas, the Apollo 3060 and 4060 showed small problems with reset and Guru behaviour. A hard reset (Ctrl-Amiga-Amiga) works, but under certain conditions a soft reset, for example after a Guru, freezes the card. There are firmware updates and patches that change this behaviour. I wanted a solution for people who do not want to touch the card itself. First I described a manual workaround as a HowTo, then I replaced it with a real tool: one command in the Startup-Sequence. Apollo Fix belongs to my Apollo projects [Apollo 4060 Overclocking](../apollo4060oc/), [Apollo Voltage Regulator](../apollovoltageregulator/) and [Thermal Mod](../thermalmod/). They all serve stable operation of the Apollo beyond its specifications.

### Background

The cause of the instability and of the soft-reset problems was fairly easy to see. Libraries normally end up in the memory of the Apollo. That memory is unusual: it is only activated later, through `expansion.library`. The mainboard Fast RAM, in contrast, is directly reachable. So I make sure that the libraries are loaded there. Technically, all 68040 and 68060 libraries are affected. With the original Apollo libraries it sometimes works without any workaround. There are problems with the alternative libraries from Carsten Schlote and from Phase5.

The HowTo explains the memory design in more detail. The Apollo memory is not mapped as one block but in two parts. Depending on the size of the memory module, it also sits in the middle of the accelerator-memory window instead of at the start. Normally, the operating system scans the memory of an A3000/A4000 accelerator and maps it without AutoConfig. It tests the range from `$0800.0000` to `$1000.0000` (128 MB). On Apollos with less than 128 MB, this routine finds nothing, and the accelerator memory appears later through AutoConfig. One of the firmware patches only runs on fully populated (128 MB) Apollos: it bypasses AutoConfig and enables the memory at once, so that it is mapped like on a CyberStorm MK2.

The most important part is the 060 library. Once it is loaded into the mainboard memory, the system is fully soft-reset capable again, and crashes show up immediately as a Guru again. This is also why Apollo accelerators should always be used with mainboard memory.

### Project History

On 9 May 2013, I posted the HowTo "HowTo: Einfacher ApolloFix" in the A1K forum. It describes a workaround that needs no changes to the card. Lemmy replied the next day that he wanted to test it again with his Apollo.

On 26 May 2013, I published Apollo Fix 1.0 in the A1K forum as a new tool of mine. The HowTo was no longer needed. On 27 May 2013, I pointed to the tool in the HowTo thread: I had taken the trouble to write a real patch, and one command before SetPatch in the Startup-Sequence is enough. In my first post about the tool I also listed a to-do: correcting the Kickstart version string bug (Boing Bag) when running on an Apollo, which is purely cosmetic.

On 28 May 2013, a forum member could not open the file. The attachment is not an archive: it is the tool itself with `.pdf` appended to its name, and the extension has to be removed. Another member, huepper, explained the installation steps. I added that `run` and `> NIL:` are not needed in front of the call, and that it is even better without them.

On 28 June 2013, FaszinationAMIGA reported that Apollo Fix works very well on his A4000D. A day earlier, tbone had asked whether it also helps an A1200 with an Apollo 040. I answered that it does not: the tool is for Big Box Amigas with mainboard Fast RAM, because the A1200 has no Fast RAM of its own except the memory on the accelerator.

Version 1.1 was only an intermediate step towards a more extended handling of the 68060 library. Version 1.2 is dated 5 April 2014 and takes both the 68040 and the 68060 library into account. According to the source code, it also works with Kickstart 2.0 and newer. Of version 1.2, I only have the source code, no binary.

In October 2016, Taschenlampe asked in the thread how to check whether the tool is active and whether an advantage can be measured. The answer is in the section "Checking whether it works" below.

### Technical Description

The manual workaround from the HowTo needs `ChangeMemPri` or `SetMemPri` from Aminet. In the Startup-Sequence, the priority of the mainboard memory is raised above that of the accelerator memory for a while, before SetPatch runs. After SetPatch, it is set back to its original value. The HowTo gives these commands as an example:

```
SetMemPri "expansion memory" 70
; ... SetPatch runs here ...
SetMemPri "expansion memory" 30
```

Apollo Fix does the same thing in a single call. I wrote it in 68k assembler. According to the source code, it works in these steps:

1. It checks the Kickstart version and the CPU. On older systems or without a 68040 or higher, it does nothing and exits. Version 1.0 needs Kickstart 3.1 (v40) or newer, version 1.2 needs Kickstart 2.0 (v36) or newer.
2. It searches the memory list for the node named `expansion memory` with priority 30, which is the mainboard Fast RAM. Without mainboard Fast RAM, nothing is changed.
3. It raises the priority of that node to 127, so it is first in line. The list is protected with `Forbid`/`Permit` while it is changed.
4. It opens the CPU library and closes it again at once, so that it is loaded into the mainboard Fast RAM. Version 1.0 opens `68040.library`. Version 1.2 detects a 68060 and opens `68060.library` in that case.
5. It sets the priority back to 30.

Version 1.2 also searches the memory list more robustly than version 1.0. The forum lists the attachment of version 1.0 with a size of 312 bytes. The call needs no `run` and no `> NIL:`. The full source code of both versions is further down on this page.

### Features

- Loads the 68040/68060 library into the mainboard Fast RAM
- Considerably more stable operation, especially at soft reset (Apollo)
- Replaces the manual `SetMemPri` workaround from the HowTo
- Version 1.2 takes both the 68040 and the 68060 library into account
- Does nothing (and changes nothing) without mainboard Fast RAM
- A single small file and one line in the Startup-Sequence
- No `run` or `> NIL:` needed

### Requirements

- Amiga 3000 or 4000 (Big Box) with mainboard Fast RAM; without it, the tool changes nothing
- Apollo accelerator with a 68040 or 68060 (the HowTo names the Apollo 3060 and 4060)
- Kickstart 3.1 or newer for version 1.0, Kickstart 2.0 or newer for version 1.2
- At least 4 MB of mainboard Fast RAM. This value is a rough estimate, and it applies to the workaround as well as to the tool.

Tested with an Apollo 4060 and Kickstart 3.1.

I only suspected that the tool might also contribute to stability on other accelerators ("maybe"); this was not confirmed in the thread.

### Installation and Usage

**As always, I accept no liability.**

1. Download the attachment `ApolloFix.pdf` (version 1.0) from the forum thread. It is not a PDF and not an archive.
2. Remove the `.pdf` ending from the name, so that the file is called `ApolloFix`.
3. Copy `ApolloFix` to `C:`.
4. Add this line to the Startup-Sequence **before** SetPatch:

```
C:ApolloFix
```

### Checking whether it works

With the tool SysInfo you can see in which memory range the 68040/68060 library was loaded:

- `$0800.0000`–`$1000.0000`: the tool did **not** do its job.
- `$0700.0000`–`$0800.0000`: everything is fine.

### Known Limitations

- It only works with mainboard Fast RAM. Without it, nothing is changed. It does not help an A1200, which has no Fast RAM of its own apart from the memory on the accelerator.
- The benefit for other accelerators than Apollo is unconfirmed.
- The cosmetic Kickstart version string bug (Boing Bag) in Apollo operation was listed as a to-do in the first post about the tool. It was probably never fixed; I found no indication of a fix.

### Version History

| Version | Date | Notes |
|---------|------|-------|
| — (HowTo) | 2013-05-09 | Manual workaround with `SetMemPri`/`ChangeMemPri`, no tool |
| 1.0 | 2013-05-26 | Published in the A1K forum as attachment `ApolloFix.pdf` (to be renamed to `ApolloFix`), 312 bytes. Opens `68040.library`; needs Kickstart 3.1 or newer |
| 1.1 | — | Intermediate step towards a more extended handling of the 68060 library |
| 1.2 | 2014-04-05 | Takes both the 68040 and the 68060 library into account: detects the 68060 and opens `68060.library` in that case; works with Kickstart 2.0 and newer; more robust memory-list search |

---

## Deutsch

### Übersicht

Apollo Fix ist ein sehr kleines Tool für Amiga 3000 und 4000, die Mainboard-FastMem haben und eine Apollo-Turbokarte tragen. Man ruft es einmal in der Startup-Sequence vor SetPatch auf. Es sorgt dafür, dass die 68040- oder 68060-Library ins Mainboard-FastMem geladen wird. Das ergibt einen erheblich stabileren Betrieb, besonders im Soft-Reset-Verhalten von Apollo-Systemen. Es ist ein reiner Software-Fix: An der Hardware wird nichts geändert.

### Warum es entstand

In Big-Box-Amigas zeigten die Apollo 3060 und 4060 kleine Probleme beim Reset und beim Guru-Verhalten. Ein Hard-Reset (Affengriff) funktioniert, aber unter bestimmten Bedingungen lässt ein Soft-Reset, zum Beispiel nach einem Guru, die Karte einfrieren. Es gibt Firmware-Updates und Patches, die dieses Verhalten ändern. Ich wollte eine Lösung für alle, die nicht an der Karte selbst schrauben möchten. Zuerst habe ich einen manuellen Workaround als HowTo beschrieben, dann habe ich ihn durch ein richtiges Tool ersetzt: ein Befehl in der Startup-Sequence. Apollo Fix gehört zu meinen Apollo-Projekten [Apollo 4060 Overclocking](../apollo4060oc/), [Apollo Voltage Regulator](../apollovoltageregulator/) und [Thermal Mod](../thermalmod/). Sie dienen alle dem stabilen Betrieb der Apollo über die Spezifikationen hinaus.

### Hintergrund

Die Ursache für das instabile Verhalten und die Soft-Resets war relativ leicht zu erkennen. Libraries landen normalerweise im Speicher der Apollo. Dieser Speicher ist ungewöhnlich: Er wird erst später über die `expansion.library` aktiviert. Das Mainboard-FastMem dagegen ist auch so direkt erreichbar. Also sorge ich dafür, dass die Libraries dort geladen werden. Technisch betrachtet sind alle 68040- und 68060-Libraries betroffen. Mit den originalen Apollo-Libraries geht es teilweise auch ohne Workaround. Probleme gibt es mit den alternativen Libraries von Carsten Schlote und von Phase5.

Das HowTo erklärt das Speicherdesign genauer. Der Apollo-Speicher wird nicht am Stück eingebunden, sondern in zwei Teilstücken. Je nach Größe des Speichermoduls liegt er außerdem mitten im Fenster des Turbokarten-Speichers statt an dessen Anfang. Normalerweise scannt das Betriebssystem den Speicher einer A3000/A4000-Turbokarte und bindet ihn ohne AutoConfig ein. Dabei wird der Bereich von `$0800.0000` bis `$1000.0000` (128 MB) abgetestet. Bei Apollos mit weniger als 128 MB greift diese Routine ins Leere, und der Turbokarten-Speicher erscheint später über AutoConfig. Einer der Firmware-Patches läuft nur auf voll bestückten (128 MB) Apollos: Er umgeht AutoConfig und schaltet den Speicher sofort scharf, sodass er eingebunden wird wie bei einer CyberStorm MK2.

Am wichtigsten ist die 060.library. Wenn sie ins Mainboard-Mem geladen wird, ist das System wieder voll Soft-Reset-fähig, und Abstürze sind sofort wieder als Guru erkennbar. Deshalb sollten Apollo-Turbokarten immer mit Mainboard-Mem betrieben werden.

### Projektgeschichte

Am 9. Mai 2013 habe ich im A1K-Forum das HowTo „HowTo: Einfacher ApolloFix“ gepostet. Es beschreibt einen Workaround, der ohne Änderungen an der Karte auskommt. Lemmy antwortete am nächsten Tag, dass er seine Apollo noch einmal anwerfen und testen wolle.

Am 26. Mai 2013 habe ich Apollo Fix 1.0 im A1K-Forum als neues Tool von mir veröffentlicht. Das HowTo war damit nicht mehr nötig. Am 27. Mai 2013 habe ich im HowTo-Thread auf das Tool hingewiesen: Ich hätte mir die Mühe gemacht, einen echten Patch zu schreiben, und ein Befehl vor SetPatch in der Startup-Sequence genüge. In meinem ersten Beitrag zum Tool habe ich außerdem eine offene Aufgabe genannt: die Korrektur des Fehlers im Kickstart-Versionsstring (Boing Bag) im Apollo-Betrieb, rein kosmetisch.

Am 28. Mai 2013 konnte ein Forenmitglied die Datei nicht öffnen. Der Anhang ist kein Archiv, sondern das Tool selbst mit angehängtem `.pdf` im Namen, und diese Endung muss entfernt werden. Ein anderes Mitglied, huepper, erklärte die Installationsschritte. Ich ergänzte, dass vor dem Aufruf weder `run` noch `> NIL:` nötig sind und es ohne sogar besser ist.

Am 28. Juni 2013 meldete FaszinationAMIGA, dass Apollo Fix auf seinem A4000D sehr gut funktioniert. Einen Tag zuvor hatte tbone gefragt, ob es auch einem A1200 mit Apollo 040 hilft. Ich antwortete, dass das nicht der Fall ist: Das Tool ist für Big-Box-Amigas mit Mainboard-FastMem gedacht, weil der A1200 außer dem Speicher auf der Turbokarte kein eigenes FastMem hat.

Version 1.1 war nur ein Zwischenschritt in Richtung einer erweiterten Behandlung der 68060-Library. Version 1.2 trägt das Datum 5. April 2014 und berücksichtigt sowohl die 68040- als auch die 68060-Library. Laut Quelltext läuft sie außerdem mit Kickstart 2.0 und neuer. Von Version 1.2 habe ich nur den Quelltext, kein Binary.

Im Oktober 2016 fragte Taschenlampe im Thread, wie man prüfen kann, ob das Tool aktiv ist, und ob sich ein Vorteil messen lässt. Die Antwort steht unten im Abschnitt „Prüfen, ob es wirkt“.

### Technische Beschreibung

Der manuelle Workaround aus dem HowTo braucht `ChangeMemPri` oder `SetMemPri` aus dem Aminet. In der Startup-Sequence wird die Priorität des Mainboard-Speichers vor dem Lauf von SetPatch eine Weile über die des Turbokarten-Speichers gehoben. Nach SetPatch kommt sie wieder auf den ursprünglichen Wert. Das HowTo nennt diese Befehle als Beispiel:

```
SetMemPri "expansion memory" 70
; ... SetPatch läuft hier ...
SetMemPri "expansion memory" 30
```

Apollo Fix macht dasselbe in einem einzigen Aufruf. Ich habe es in 68k-Assembler geschrieben. Laut Quelltext arbeitet es in diesen Schritten:

1. Es prüft die Kickstart-Version und die CPU. Bei älteren Systemen oder ohne 68040 oder höher tut es nichts und beendet sich. Version 1.0 braucht Kickstart 3.1 (v40) oder neuer, Version 1.2 braucht Kickstart 2.0 (v36) oder neuer.
2. Es sucht in der Speicherliste den Knoten namens `expansion memory` mit Priorität 30, das ist das Mainboard-FastMem. Ohne Mainboard-FastMem wird nichts geändert.
3. Es hebt die Priorität dieses Knotens auf 127, damit er an erster Stelle steht. Beim Ändern der Liste schützen `Forbid`/`Permit` sie.
4. Es öffnet die CPU-Library und schließt sie sofort wieder, damit sie ins Mainboard-FastMem geladen wird. Version 1.0 öffnet die `68040.library`. Version 1.2 erkennt eine 68060 und öffnet in dem Fall die `68060.library`.
5. Es setzt die Priorität wieder auf 30 zurück.

Version 1.2 durchsucht die Speicherliste außerdem robuster als Version 1.0. Das Forum nennt für den Anhang von Version 1.0 eine Größe von 312 Bytes. Der Aufruf braucht weder `run` noch `> NIL:`. Der vollständige Quelltext beider Versionen steht weiter unten auf dieser Seite.

### Funktionen

- Lädt die 68040/68060-Library ins Mainboard-FastMem
- Erheblich stabilerer Betrieb, besonders beim Soft-Reset (Apollo)
- Ersetzt den manuellen `SetMemPri`-Workaround aus dem HowTo
- Version 1.2 berücksichtigt sowohl die 68040- als auch die 68060-Library
- Tut nichts (und ändert nichts) ohne Mainboard-FastMem
- Eine einzige kleine Datei und eine Zeile in der Startup-Sequence
- Kein `run` und kein `> NIL:` nötig

### Voraussetzungen

- Amiga 3000 oder 4000 (Big Box) mit Mainboard-FastMem; ohne ändert das Tool nichts
- Apollo-Turbokarte mit 68040 oder 68060 (das HowTo nennt die Apollo 3060 und 4060)
- Kickstart 3.1 oder neuer für Version 1.0, Kickstart 2.0 oder neuer für Version 1.2
- Mindestens 4 MB Mainboard-FastMem. Dieser Wert ist grob geschätzt und gilt für den Workaround ebenso wie für das Tool.

Getestet mit einer Apollo 4060 und Kickstart 3.1.

Dass das Tool auch bei anderen Turbokarten zur Stabilität beitragen kann, habe ich nur vermutet („vielleicht“); im Thread wurde das nicht bestätigt.

### Installation und Verwendung

**Wie immer: keine Haftung.**

1. Den Anhang `ApolloFix.pdf` (Version 1.0) aus dem Forenthread herunterladen. Er ist weder ein PDF noch ein Archiv.
2. Die Endung `.pdf` aus dem Namen entfernen, sodass die Datei `ApolloFix` heißt.
3. `ApolloFix` nach `C:` kopieren.
4. Diese Zeile **vor** SetPatch in die Startup-Sequence einfügen:

```
C:ApolloFix
```

### Prüfen, ob es wirkt

Mit dem Tool SysInfo sieht man, in welchem Speicherbereich die 68040/68060-Library geladen wurde:

- `$0800.0000`–`$1000.0000`: Das Tool hat seine Arbeit **nicht** gemacht.
- `$0700.0000`–`$0800.0000`: Alles in Ordnung.

### Bekannte Einschränkungen

- Es funktioniert nur mit Mainboard-FastMem. Ohne wird nichts geändert. Einem A1200 hilft es nicht, weil er außer dem Speicher auf der Turbokarte kein eigenes FastMem hat.
- Der Nutzen bei anderen Turbokarten als Apollo ist unbestätigt.
- Der kosmetische Fehler im Kickstart-Versionsstring (Boing Bag) im Apollo-Betrieb stand im ersten Beitrag zum Tool als offene Aufgabe. Er wurde vermutlich nie behoben; ich habe keinen Hinweis auf eine Korrektur gefunden.

### Versionsgeschichte

| Version | Datum | Beschreibung |
|---------|-------|--------------|
| — (HowTo) | 2013-05-09 | Manueller Workaround mit `SetMemPri`/`ChangeMemPri`, kein Tool |
| 1.0 | 2013-05-26 | Im A1K-Forum als Anhang `ApolloFix.pdf` veröffentlicht (in `ApolloFix` umzubenennen), 312 Bytes. Öffnet die `68040.library`; braucht Kickstart 3.1 oder neuer |
| 1.1 | — | Zwischenschritt in Richtung einer erweiterten Behandlung der 68060-Library |
| 1.2 | 2014-04-05 | Berücksichtigt sowohl die 68040- als auch die 68060-Library: erkennt die 68060 und öffnet dann die `68060.library`; läuft mit Kickstart 2.0 und neuer; robustere Suche in der Speicherliste |

---

## Source Code / Quelltext

Assembler source of both versions, written by me. / Assembler-Quelltext beider Versionen, von mir geschrieben.

Both sources are free to use. / Beide Quelltexte sind frei verwendbar.

<details>
<summary>Apollo Fix 1.0 (2013-05-26): source code / Quelltext</summary>

```asm
;=======================================================================
; ApolloFix 1.0 (26.05.2013) by Andre "Ratte" Pfeiffer
;=======================================================================

; --- exec.library LVOs -------------------------------------------------
_LVOForbid       = -132
_LVOPermit       = -138
_LVORemove       = -252
_LVOEnqueue      = -270
_LVOFindName     = -276
_LVOCloseLibrary = -414
_LVOOpenLibrary  = -552

; --- ExecBase / Node Offsets -------------------------------------------
LIB_VERSION      = 20          ; ExecBase->LibNode.lib_Version
AttnFlags        = $128        ; UWORD
MemList          = $142        ; struct List
LN_PRI           = 9           ; Node->ln_Pri
AFB_68040        = 3

;=======================================================================
		SECTION	ApolloFix,CODE

Start:
		move.l	4.w,a6			; a6 = SysBase
		moveq	#0,d0
		move.w	LIB_VERSION(a6),d0
		cmpi.w	#39,d0
		bls.w	Exit			; Kickstart <= 39 -> nichts tun
		btst	#AFB_68040,AttnFlags+1(a6)
		beq.w	Exit			; keine 68040+ -> nichts tun

		jsr	_LVOForbid(a6)

		movea.l	a6,a0
		adda.l	#MemList,a0		; a0 = &SysBase->MemList
		lea	ExpMemName.l,a1		; "expansion memory"

; Alle Knoten namens "expansion memory" durchsuchen, bis einer mit
; Prioritaet 30 gefunden ist (MainboardFastMem)

FindLoop:
		jsr	_LVOFindName(a6)
		movea.l	d0,a0
		beq.w	ExitPermit
		moveq	#30,d0
		cmp.b	LN_PRI(a0),d0
		bne.w	FindLoop

		; Knoten gefunden: Prioritaet auf 127 anheben

		movea.l	a0,a1
		movea.l	a0,a5			; a5 = MemHeader merken
		jsr	_LVORemove(a6)
		movea.l	a5,a1
		movea.l	a6,a0
		adda.l	#MemList,a0
		move.b	#127,LN_PRI(a1)
		jsr	_LVOEnqueue(a6)
		jsr	_LVOPermit(a6)

		; 68040.library oeffnen und gleich wieder schliessen

		moveq	#0,d0
		lea	Name040.l,a1
		jsr	_LVOOpenLibrary(a6)
		movea.l	d0,a1
		beq.w	NoLib
		jsr	_LVOCloseLibrary(a6)

NoLib:
		; Prioritaet wieder auf 30 zuruecksetzen

		jsr	_LVOForbid(a6)
		movea.l	a5,a1
		jsr	_LVORemove(a6)
		movea.l	a5,a1
		movea.l	a6,a0
		adda.l	#MemList,a0
		move.b	#30,LN_PRI(a1)
		jsr	_LVOEnqueue(a6)

ExitPermit:
		jsr	_LVOPermit(a6)

Exit:
		moveq	#0,d0
		rts

;-----------------------------------------------------------------------
ExpMemName:
		dc.b	"expansion memory",0
		dc.b	0	
Name040:
		dc.b	"68040.library",0
Version:
		dc.b	"$VER: ApolloFix 1.0 (26.05.2013)",13,"-=Andr",$e9," ",$22,"Ratte",$22," Pfeiffer=-",0
		cnop	0,4
```

</details>

<details>
<summary>Apollo Fix 1.2 (2014-04-05): source code / Quelltext</summary>

```asm
;=======================================================================
; ApolloFix 1.2 (05.04.2014) by Andre "Ratte" Pfeiffer
;=======================================================================

; --- exec.library LVOs -------------------------------------------------
_LVOSupervisor   = -30
_LVOForbid       = -132
_LVOPermit       = -138
_LVORemove       = -252
_LVOEnqueue      = -270
_LVOFindName     = -276
_LVOCloseLibrary = -414
_LVOOpenLibrary  = -552

; --- ExecBase / Node Offsets -------------------------------------------
LIB_VERSION      = 20          ; ExecBase->LibNode.lib_Version
AttnFlags        = $128        ; UWORD
MemList          = $142        ; struct List
LN_PRI           = 9           ; Node->ln_Pri
AFB_68040        = 3

; --- Vektor-Offset -----------------------------------------------------
VEC_ILLEGAL      = $10

;=======================================================================
		SECTION	ApolloFix,CODE

Start:
		move.l	4.w,a6			; a6 = SysBase
		moveq	#0,d0
		move.w	LIB_VERSION(a6),d0
		cmpi.w	#35,d0
		bls.w	Exit			; Kickstart < 2.0 (v36) -> nichts tun
		btst	#AFB_68040,AttnFlags+1(a6)
		beq.w	Exit			; keine 68040+ -> nichts tun

		jsr	_LVOForbid(a6)		; ab hier bis Permit: Liste stabil

		movea.l	a6,a0
		adda.l	#MemList,a0		; a0 = &SysBase->MemList

; Alle Knoten namens "expansion memory" durchsuchen,
; bis einer mit Prioritaet 30 gefunden ist. (MainboardFastMem)
; a0 = Liste bzw. letzter Treffer (FindName macht ab dort weiter)

FindLoop:
		lea	ExpMemName.l,a1		; a1 jedes Mal neu laden (Scratch!)
		jsr	_LVOFindName(a6)
		tst.l	d0			; explizit testen
		beq.w	ExitPermit		; nicht gefunden
		movea.l	d0,a0			; (MOVEA aendert keine Flags)
		moveq	#30,d0
		cmp.b	LN_PRI(a0),d0
		bne.w	FindLoop

		; Knoten gefunden: Prioritaet auf 127 anheben

		movea.l	a0,a1
		movea.l	a0,a5			; a5 = MemHeader merken
		jsr	_LVORemove(a6)
		movea.l	a5,a1
		movea.l	a6,a0
		adda.l	#MemList,a0
		move.b	#127,LN_PRI(a1)
		jsr	_LVOEnqueue(a6)		; neu einsortiert (ganz vorne)
		jsr	_LVOPermit(a6)

		; passende CPU-Library oeffnen und gleich wieder schliessen

		bsr.w	Detect060
		tst.l	d0
		beq.w	Use040
		lea	Name060.l,a1
		bra.w	DoOpen

Use040:
		lea	Name040.l,a1

DoOpen:
		moveq	#0,d0
		jsr	_LVOOpenLibrary(a6)
		tst.l	d0
		beq.w	NoLib
		movea.l	d0,a1
		jsr	_LVOCloseLibrary(a6)

NoLib:
		; Prioritaet wieder auf 30 zuruecksetzen

		jsr	_LVOForbid(a6)
		movea.l	a5,a1
		jsr	_LVORemove(a6)
		movea.l	a5,a1
		movea.l	a6,a0
		adda.l	#MemList,a0
		move.b	#30,LN_PRI(a1)
		jsr	_LVOEnqueue(a6)

ExitPermit:
		jsr	_LVOPermit(a6)

Exit:
		moveq	#0,d0
		rts

;-----------------------------------------------------------------------
; Detect060: d0 = 1 wenn 68060 (MOVEC PCR existiert), sonst 0
;-----------------------------------------------------------------------

Detect060:
		movem.l	d2-d7/a2-a6,-(sp)
		lea	SuperCode.l,a5
		jsr	_LVOSupervisor(a6)
		move.l	d2,d0
		movem.l	(sp)+,d2-d7/a2-a6
		rts

; laeuft im Supervisor-Modus

SuperCode:
		moveq	#1,d2			; Annahme: 68060
		lea	IllegalHandler.l,a2
		movec	vbr,a3
		move.l	VEC_ILLEGAL(a3),d3	; alten Vektor sichern
		nop
		cpusha	dc
		move.l	a2,VEC_ILLEGAL(a3)	; eigener Illegal-Handler
		nop
		movec	pcr,d0			; nur auf dem 68060 gueltig
		move.l	d3,VEC_ILLEGAL(a3)	; Vektor zurueck
		nop
		cpusha	dc
		rte

IllegalHandler:
		addi.l	#4,2(sp)		; MOVEC (4 Bytes) ueberspringen
		moveq	#0,d2			; kein 68060
		rte

;-----------------------------------------------------------------------
ExpMemName:
		dc.b	"expansion memory",0
		dc.b	0
Name040:
		dc.b	"68040.library",0
Name060:
		dc.b	"68060.library",0
Version:
		dc.b	"$VER: ApolloFix 1.2 (05.04.2014) by Andr",$e9," ",$22,"Ratte",$22," Pfeiffer",0
		cnop	0,4
```

</details>

---

## Gallery / Galerie

### Screenshots

<!-- TODO: Gedacht sind: (1) die Zeile `C:ApolloFix` in der Startup-Sequence vor SetPatch; (2) die SysInfo-Anzeige, in welchem Speicherbereich die 68040/68060-Library liegt (ohne und mit Tool). Der Autor reicht die Bilder nach. -->

---

## Downloads

| File / Datei | Version | Date / Datum | Source / Quelle |
|---|---|---|---|
| [ApolloFix.pdf](https://www.a1k.org/forum/index.php?attachments/69517/) | 1.0 | 2013-05-26 | A1K forum attachment; not a PDF, remove the `.pdf` ending / A1K-Forum-Anhang; kein PDF, die Endung `.pdf` entfernen |

Of version 1.2, I only have the source code (see Source Code), no binary. / Von Version 1.2 habe ich nur den Quelltext (siehe Quelltext), kein Binary.

---

## References / Quellen

- A1K forum, thread "ApolloFix - auch bei anderen TKs hilfreich", started 2013-05-26 by Ratte, 12 posts up to 2016-10-02:

<https://www.a1k.org/forum/index.php?threads/38296/>

- A1K forum, thread "HowTo: Einfacher ApolloFix", started 2013-05-09 by Ratte, 3 posts up to 2013-05-27:

<https://www.a1k.org/forum/index.php?threads/37920/>

- Source code of Apollo Fix 1.0 (2013-05-26) and 1.2 (2014-04-05), on this page / Quelltext von Apollo Fix 1.0 und 1.2, auf dieser Seite

---

## Notes / Hinweise

**EN:** Thanks to FaszinationAMIGA for testing on an A4000D and to huepper for explaining the installation in the thread.

**DE:** Danke an FaszinationAMIGA für den Test auf einem A4000D und an huepper für die Installationserklärung im Thread.

---

<sub>Project page last updated / Seite zuletzt aktualisiert: 2026-12-09</sub>
