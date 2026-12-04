# One4All / All-in-one start-up tuning for the Amiga 4000 with 68030 or 68EC030

> **EN:** One4All is a small assembler program for the Amiga 4000 with a 68030 or 68EC030 processor. One command switches on the CPU caches and burst modes, moves the vector base into Fast RAM, sets Ramsey and Gary to their faster modes and switches off the audio filter. It also adds NoClick for the floppy drives and BlackBorder.
>
> **DE:** One4All ist ein kleines Assemblerprogramm für den Amiga 4000 mit 68030- oder 68EC030-Prozessor. Ein Befehl schaltet die CPU-Caches und Burst-Modi ein, verlegt die Vektorbasis ins Fast RAM, stellt Ramsey und Gary auf ihre schnelleren Modi und schaltet den Audiofilter ab. Dazu kommen NoClick für die Diskettenlaufwerke und BlackBorder.

## Release Information / Eckdaten

| | |
|---|---|
| **Project start / Projektbeginn** | 2009-05 |
| **First release / Erste Veröffentlichung** | 2009-05-05 (version 1.0, source code in the A1K forum / Quelltext im A1K-Forum) |
| **Latest version / Aktuelle Version** | 1.1 (2009-07-12) |
| **Platform / Plattform** | Amiga 4000 with 68030 or 68EC030, Fast RAM, Ramsey revision G / Amiga 4000 mit 68030 oder 68EC030, Fast RAM, Ramsey-Revision G |
| **Type / Art** | Software |
| **Distribution / Verbreitung** | Source code in a thread of the A1K forum; archive with executable: *zu ergänzen / to be added* |
| **License / Lizenz** | Open source, free to use / Open Source, frei verwendbar |
| **Related projects / Verwandte Projekte** | none / keine |

<!-- TODO Status (abgeschlossen?) und Verbreitung (Fundort des Archivs mit der ausführbaren Datei) vom Autor erfragen. -->

---

## English

### Overview

One4All is a small assembler program for the Amiga 4000 with a 68030 or 68EC030 CPU. With a single command it makes a series of settings that are otherwise patched into the system with several tools such as MCP, the system preferences or MagiCX:

- instruction cache and data cache are switched on, each with burst mode,
- the vector base register (VBR) is moved into Fast RAM,
- the Ramsey memory controller is switched from its 80 ns to its 60 ns mode,
- Gary is switched to its fast mode (no bus timeouts),
- the audio filter is switched off (the comment in the source mentions the power LED as well).

In addition, NoClick keeps the floppy drives from clicking, and BlackBorder switches on a black screen border. The name stands for "one for all": the tool contains all the optimised settings that are possible for such an Amiga 4000. The source code was published in the A1K forum in May and July 2009.

### Why it was made

My aim was to have everything that is otherwise patched into the system piece by piece with MCP, system preferences, MagiCX and similar tools available in one single command. As I wrote in the forum, it contains nothing new. It is a small, rounded all-in-one tool, and it was also a good opportunity to document some assembler source. I first posted the code as a puzzle ("who finds out what it does?") before I revealed the function.

One4All is a program of my own, built on the known hardware registers of the A4000.

### Background

On a stock system the 68030 is set up cautiously. As I explained in the forum, before SetPatch only the instruction cache is enabled, and SetPatch itself did not switch on the data burst. The faster Gary setting and the faster memory timing can cause problems with slow memory modules and with individual Zorro expansions. That is why such settings are not made by default. Anyone who knows their own system can switch them on, and One4All does this in one go.

### Project History

On 3 May 2009 I posted a piece of assembler source in the A1K forum thread "Rückkehr zum Amiga-Coding - Need Resources" and asked who could work out what it does. Several members got close within a day. Alexco recognised the supervisor mode, the 68030 flags, the move of the VBR and the check of the Ramsey revision. scott identified the registers `$DE0000` (Gary) and `$DE0003`/`$DE0043` (Ramsey) and suspected a SpeedRamsey program for the A4000.

On 5 May 2009, shortly after midnight, I revealed the function. In the same thread I estimated that the combined settings give an Amiga 4000 with a 68030 about 15 % more performance. Later that day I posted the current state with NoClick and BlackBorder, which I had added the night before. It carries the version string 1.0 (5.5.09).

That day the forum members also reviewed the code. karsten found that the routine copied only 256 bytes of the vector table instead of the 1 KB the comment promised. Other tips concerned code size and speed (for example a `dbra` loop and fewer single bit instructions); they are not part of version 1.1. Scrat asked why I did not use the Exec function `CacheControl()`. My answer was that the VBR has no system function either, so it has to be set directly, and the cache bits are easier to explain that way. I also kept the all-or-nothing design on purpose, without partial functions (see below).

In the same post I also mentioned that I did not intend to build FastROM into it, but that I was planning an MMU rekick.

On 12 July 2009 I posted the corrected version 1.1 (12.07.09) in the same thread, for the A4000 with 68030 only.

<!-- TODO: Gab es spätere Versionen außerhalb des Threads? Seiten 1 und 2 des Threads (threads/15871) wurden nicht gesichtet: Thread-Eröffnung und eventuelle frühere Erwähnungen fehlen. -->

### Technical Description

One4All is written in 68k assembler. The program starts like a normal command, from the Shell or from the Workbench; the start-up code handles both cases. It does not use the command line.

1. **Check and memory.** Version 1.1 first checks the Exec version and stops if it is not higher than 39. Then it requests 1 KB of cleared public Fast RAM. If there is none, the program stops with return code 5.
2. **Supervisor routine.** With task switching briefly switched off, a routine runs in supervisor mode. It only does anything if all of these are true: the CPU is a 68030 (and not a 68040 or better), the Ramsey register `$DE0043` contains the value `$0F` (marked "Version G" in the source), and the VBR has not been moved yet. If one condition fails, nothing is changed, the memory is released again and the return code is 5.
3. **What the routine sets.**
    - The vector table is copied into the new Fast RAM block and the VBR is set to it. The block stays allocated.
    - In the CACR of the 68030, the bits for instruction cache, instruction burst, data cache and data burst are set.
    - Ramsey is switched to 60 ns with `bset #4,$DE0003`.
    - Gary is switched to fast mode (no bus timeouts, DTACK) with a write of `$00` to `$DE0000`.
    - The audio filter is switched off with `bset #1,$BFE001`.
4. **NoClick.** After a successful run, the program opens `trackdisk.device` for units 3 down to 0 and sets the NoClick flag, so the floppy drives do not click.
5. **BlackBorder.** Finally it sets a flag in `graphics.library` and has `intuition.library` rebuild the display.

I deliberately did not build in partial functions, for example only BlackBorder and NoClick without Ramsey, Gary and caches. If the black border appears, everything worked. If it does not, nothing was changed.

<!-- TODO: Abgeleitetes (aus dem Quelltext gelesen, bitte prüfen): Exec-Version-Prüfung "größer 39", Rückgabewert 5, Block bleibt belegt, NoClick auf den Einheiten 3 bis 0, BlackBorder über graphics.library und Intuition. -->

### Features

- Instruction and data cache with burst mode in one step (68030)
- Vector base register moved into Fast RAM
- Ramsey to 60 ns mode, Gary to fast mode
- Audio filter switched off
- NoClick for the floppy drives
- BlackBorder
- All or nothing: the black border is the sign that everything was set

### Requirements

- Amiga 4000 with a 68030 or 68EC030 processor (for these settings it makes no difference whether it is the full 68030 or the EC variant)
- Fast RAM
- Ramsey revision G (register value `$0F` at `$DE0043`)
- Exec version higher than 39 for version 1.1, `graphics.library` 39 and `intuition.library` 36

<!-- TODO: Mit welchem Assembler wurde der Quelltext übersetzt? -->

### Installation and Usage

One4All is started like any other command. The source takes no parameters.

<!-- TODO: Dateiname der ausführbaren Datei, empfohlener Platz im Start (vor oder nach SetPatch, Startup-Sequence?) und Hinweis zum Rückgabewert vom Autor ergänzen. -->

### Known Limitations

- 68030 and 68EC030 only. On a 68040 or 68060 the program does nothing, because the 68030 cache settings do not fit those processors.
- Only for Ramsey revision G. Other revisions are not touched.
- Without Fast RAM, nothing is changed.
- Slow memory modules and individual Zorro expansions may have problems with the faster settings (my remark in the forum; no list of affected cards).
- Version 1.0 copied only 256 bytes of the vector table (fixed in 1.1).
- FastROM is not part of it.

### Version History

| Version | Date | Notes |
|---------|------|-------|
| (no number) | 2009-05-03 | First source in the forum, posted as a puzzle: caches and burst, VBR, Ramsey, Gary, audio filter; no NoClick or BlackBorder yet |
| 1.0 (5.5.09) | 2009-05-05 | With NoClick and BlackBorder; vector table only 256 bytes copied (error found by karsten) |
| 1.1 (12.07.09) | 2009-07-12 | Vector table copied completely (1 KB) and 1 KB block requested; Exec version check added; A4000/030 only |

---

## Deutsch

### Übersicht

One4All ist ein kleines Assemblerprogramm für den Amiga 4000 mit 68030- oder 68EC030-CPU. Mit einem einzigen Befehl nimmt es eine Reihe von Einstellungen vor, die sonst mit mehreren Werkzeugen wie MCP, den System-Einstellungen oder MagiCX ins System gepatcht werden:

- Instruction-Cache und Data-Cache werden eingeschaltet, jeweils mit Burst-Modus,
- das Vector Base Register (VBR) wird ins Fast RAM verlegt,
- der Speichercontroller Ramsey wird vom 80-ns-Modus in den 60-ns-Modus geschaltet,
- Gary wird auf den schnellen Modus geschaltet (keine Bus-Timeouts),
- der Audiofilter wird ausgeschaltet (der Kommentar im Quelltext nennt auch die Power-LED).

Zusätzlich verhindert NoClick das Klicken der Diskettenlaufwerke, und BlackBorder schaltet einen schwarzen Bildschirmrand ein. Der Name steht für „one for all“: Das Werkzeug enthält alle optimierten Einstellungen, die für einen solchen Amiga 4000 möglich sind. Den Quelltext habe ich im Mai und Juli 2009 im A1K-Forum veröffentlicht.

### Warum es entstand

Mein Ziel war, alles, was man sonst Stück für Stück mit MCP, System-Einstellungen, MagiCX und ähnlichen Werkzeugen ins System patcht, in einem einzigen Befehl zu haben. Wie ich im Forum geschrieben habe, ist es nichts Neues. Es ist ein kleines, rundes Allround-Werkzeug, und es war auch eine gute Gelegenheit, etwas Assembler-Quelltext zu dokumentieren. Den Code habe ich zuerst als Rätsel gepostet („Wer kommt hinter die Funktion?“), bevor ich die Funktion aufgelöst habe.

One4All ist ein eigenes Programm auf Basis der bekannten Hardware-Register des A4000.

### Hintergrund

Auf einem Standardsystem ist der 68030 vorsichtig eingestellt. Wie ich im Forum erklärt habe, ist vor SetPatch nur der Instruction-Cache aktiv, und SetPatch selbst schaltete den Data-Burst nicht ein. Die schnellere Gary-Einstellung und das schnellere Speichertiming können bei langsamen Speicherriegeln und bei einzelnen Zorro-Erweiterungen Probleme machen. Deshalb werden solche Einstellungen nicht standardmäßig vorgenommen. Wer sein eigenes System kennt, kann sie einschalten, und One4All erledigt das in einem Schritt.

### Projektgeschichte

Am 3. Mai 2009 habe ich im Thread „Rückkehr zum Amiga-Coding - Need Resources“ im A1K-Forum ein Stück Assembler-Quelltext gepostet und gefragt, wer herausbekommt, was es tut. Mehrere Mitglieder kamen innerhalb eines Tages nah heran. Alexco erkannte den Supervisor-Modus, die 68030-Flags, die Verlegung des VBR und die Prüfung der Ramsey-Revision. scott erkannte die Register `$DE0000` (Gary) und `$DE0003`/`$DE0043` (Ramsey) und vermutete ein SpeedRamsey-Programm für den A4000.

Am 5. Mai 2009, kurz nach Mitternacht, habe ich die Funktion aufgelöst. Im selben Thread schätzte ich, dass die Einstellungen zusammen einem Amiga 4000 mit 68030 etwa 15 % mehr Leistung bringen. Später am selben Tag habe ich den aktuellen Stand mit NoClick und BlackBorder gepostet, die ich in der Nacht zuvor ergänzt hatte. Er trägt die Versionskennung 1.0 (5.5.09).

An diesem Tag haben die Forumsmitglieder auch den Code durchgesehen. karsten fand, dass die Routine nur 256 Byte der Vektortabelle kopierte, statt des 1 KB, das der Kommentar versprach. Andere Tipps betrafen Größe und Geschwindigkeit des Codes (zum Beispiel eine `dbra`-Schleife und weniger einzelne Bit-Befehle); sie sind nicht Teil der Version 1.1. Scrat fragte, warum ich nicht die Exec-Funktion `CacheControl()` verwende. Meine Antwort: Auch das VBR hat keine Systemfunktion und muss direkt gesetzt werden, und die Cache-Bits lassen sich so besser erklären. Das Alles-oder-nichts-Prinzip habe ich ebenfalls bewusst beibehalten, ohne Teilfunktionen (siehe unten).

Im selben Beitrag erwähnte ich noch, dass ich kein FastROM einbauen wollte, aber einen MMU-Rekick plante.

Am 12. Juli 2009 habe ich im selben Thread die korrigierte Version 1.1 (12.07.09) gepostet, nur für den A4000 mit 68030.

### Technische Beschreibung

One4All ist in 68k-Assembler geschrieben. Das Programm startet wie ein normaler Befehl, von der Shell oder von der Workbench; der Startcode behandelt beide Fälle. Die Kommandozeile wird nicht verwendet.

1. **Prüfung und Speicher.** Version 1.1 prüft zuerst die Exec-Version und bricht ab, wenn sie nicht größer als 39 ist. Dann fordert sie 1 KB gelöschten öffentlichen Fast-RAM-Speicher an. Gibt es keinen, bricht das Programm mit Rückgabewert 5 ab.
2. **Supervisor-Routine.** Bei kurz abgeschaltetem Task-Wechsel läuft eine Routine im Supervisor-Modus. Sie tut nur etwas, wenn alle Bedingungen erfüllt sind: Die CPU ist ein 68030 (und kein 68040 oder besser), das Ramsey-Register `$DE0043` enthält den Wert `$0F` (im Quelltext als „Version G“ bezeichnet), und das VBR wurde noch nicht verschoben. Ist eine Bedingung nicht erfüllt, wird nichts verändert, der Speicher wird wieder freigegeben und der Rückgabewert ist 5.
3. **Was die Routine setzt.**
    - Die Vektortabelle wird in den neuen Fast-RAM-Block kopiert und das VBR darauf gesetzt. Der Block bleibt belegt.
    - Im CACR des 68030 werden die Bits für Instruction-Cache, Instruction-Burst, Data-Cache und Data-Burst gesetzt.
    - Ramsey wird mit `bset #4,$DE0003` auf 60 ns geschaltet.
    - Gary wird durch das Schreiben von `$00` nach `$DE0000` auf den schnellen Modus geschaltet (keine Bus-Timeouts, DTACK).
    - Der Audiofilter wird mit `bset #1,$BFE001` ausgeschaltet.
4. **NoClick.** Nach erfolgreichem Lauf öffnet das Programm `trackdisk.device` für die Einheiten 3 bis 0 und setzt das NoClick-Flag, damit die Diskettenlaufwerke nicht klicken.
5. **BlackBorder.** Zum Schluss setzt es ein Flag in der `graphics.library` und lässt die `intuition.library` die Anzeige neu aufbauen.

Teilfunktionen habe ich bewusst nicht eingebaut, zum Beispiel nur BlackBorder und NoClick ohne Ramsey, Gary und Caches. Erscheint der schwarze Rand, hat alles funktioniert. Erscheint er nicht, wurde nichts verändert.

### Funktionen

- Instruction- und Data-Cache mit Burst-Modus in einem Schritt (68030)
- Vector Base Register ins Fast RAM verlegt
- Ramsey auf 60-ns-Modus, Gary auf schnellen Modus
- Audiofilter abgeschaltet
- NoClick für die Diskettenlaufwerke
- BlackBorder
- Alles oder nichts: Der schwarze Rand zeigt, dass alles gesetzt wurde

### Voraussetzungen

- Amiga 4000 mit 68030- oder 68EC030-Prozessor (für diese Einstellungen spielt es keine Rolle, ob es der vollwertige 68030 oder die EC-Variante ist)
- Fast RAM
- Ramsey-Revision G (Registerwert `$0F` bei `$DE0043`)
- Exec-Version größer als 39 für Version 1.1, `graphics.library` 39 und `intuition.library` 36

### Installation und Verwendung

One4All wird wie jeder andere Befehl gestartet. Der Quelltext nimmt keine Parameter entgegen.

### Bekannte Einschränkungen

- Nur 68030 und 68EC030. Auf einem 68040 oder 68060 tut das Programm nichts, weil die 68030-Cache-Einstellungen für diese Prozessoren nicht passen.
- Nur für Ramsey-Revision G. Andere Revisionen werden nicht angefasst.
- Ohne Fast RAM wird nichts verändert.
- Langsame Speicherriegel und einzelne Zorro-Erweiterungen können mit den schnelleren Einstellungen Probleme haben (meine Bemerkung im Forum; keine Liste betroffener Karten).
- Version 1.0 kopierte nur 256 Byte der Vektortabelle (in 1.1 behoben).
- FastROM ist nicht enthalten.

### Versionsgeschichte

| Version | Datum | Beschreibung |
|---------|-------|--------------|
| (ohne Nummer) | 2009-05-03 | Erster Quelltext im Forum, als Rätsel gepostet: Caches und Burst, VBR, Ramsey, Gary, Audiofilter; noch ohne NoClick und BlackBorder |
| 1.0 (5.5.09) | 2009-05-05 | Mit NoClick und BlackBorder; Vektortabelle nur 256 Byte kopiert (Fehler von karsten gefunden) |
| 1.1 (12.07.09) | 2009-07-12 | Vektortabelle vollständig kopiert (1 KB) und 1-KB-Block angefordert; Exec-Versionsprüfung ergänzt; nur A4000/030 |

---

## Gallery / Galerie

### Screenshots

<!-- TODO: Bilder gedacht: (1) Bildschirm mit schwarzem Rand (BlackBorder) nach dem Start, (2) Benchmark vor und nach One4All (falls vorhanden), (3) ggf. A4000 mit 68030. Der Autor reicht sie nach; Ablage in images/. -->

---

## Downloads

| File / Datei | Version | Date / Datum | Source / Quelle |
|---|---|---|---|
| *zu ergänzen / to be added* | 1.1 | 2009-07-12 | *zu ergänzen / to be added*; source code: A1K forum / Quelltext: A1K-Forum |

<!-- TODO: Archiv mit der ausführbaren Datei: Dateiname, Fundort bzw. Ablage im Repo, Version und Datum eintragen. Der Forenthread ist kein Download und steht unter Quellen. -->

---

## References / Quellen

- A1K forum, thread "Rückkehr zum Amiga-Coding - Need Resources", page 3 (posts from 2009-04-17 to 2009-05-05, including the source code of 2009-05-03 and version 1.0 of 2009-05-05): <https://www.a1k.org/forum/index.php?threads/15871/page-3>
- A1K forum, same thread, page 4 (posts from 2009-05-05 to 2009-07-12, including version 1.1 of 2009-07-12): <https://www.a1k.org/forum/index.php?threads/15871/page-4>

<!-- TODO: Die Links wurden nicht geprüft; die Seiten lagen als gespeicherter Text vor. Seiten 1 und 2 des Threads fehlen. -->

---

## Notes / Hinweise

**EN:** Thanks to the forum members who looked at the code: Alexco (recognised the supervisor mode, the 68030 flags, the VBR move and the Ramsey revision check), scott (identified the Gary and Ramsey registers), Scrat (asked about `CacheControl()` and `$DE0000`), karsten (found the vector table error and gave optimisation tips) and woop (comment on the use of LVO offsets).

**DE:** Dank an die Forumsmitglieder, die sich den Code angesehen haben: Alexco (erkannte Supervisor-Modus, 68030-Flags, VBR-Verlegung und die Prüfung der Ramsey-Revision), scott (erkannte die Gary- und Ramsey-Register), Scrat (fragte nach `CacheControl()` und `$DE0000`), karsten (fand den Fehler bei der Vektortabelle und gab Optimierungstipps) und woop (Anmerkung zur Verwendung der LVO-Offsets).

<details>
<summary>Source code of version 1.1 as posted in the forum on 2009-07-12 / Quelltext der Version 1.1, wie am 2009-07-12 im Forum gepostet</summary>

```
; FILE: Source:TEST.ASM          REV: 00

StartupASM
	move.l	(4).w,a6		; ExecBase sichern
	movem.l	d0/a0,-(sp)		; Rette Kommandozeile
	clr.l	_WBenchMsg		; sicherheitshalber

; Teste, von wo gestartet wurde
; -----------------------------
	sub.l	a1,a1			; a1=0 = eigener Task
	jsr	-$126(a6)		; wo sind wir?
	move.l	d0,a4			; Adresse retten

	tst.l	$ac(a4)			; Laufen wir unter WB?
	beq.s	fromWorkbench		; wenn so

; Wir wurden vom CLI gestartet
; ----------------------------
	movem.l	(sp)+,d0/a0		; Parms Kommandozeile holen
	bra	run			; und starten

; Wir wurden von Workbench gestartet
; ----------------------------------
fromWorkbench
	lea	$5c(a4),a0		; Warten auf
	jsr	-$180(a6)		; Start-Message
	lea	$5c(a4),a0		; Message ist da
	jsr	-$174(a6)		; abholen und
	move.l	d0,_WBenchMsg		; sichen

	movem.l	(sp)+,d0/a0		; bringe Stack i.O.

run
	bsr	_main			; rufe unser Programm auf
	move.l	d0,-(sp)		; rette seinen Return-Code
	tst.l	_WBenchMsg		; gibt´s eine WB-Message
	beq.s	_exit			; nein: dann war´s CLI
	
	jsr	-$84(a6)		; keine Unterbrechung jetzt
	move.l	_WBenchMsg(pc),a1	; hole die Message
	jsr	-$17a(a6)		; und gib sie zurück

_exit
	move.l	(sp)+,d0		; hole Return-Code
	rts				; das war´s

_WBenchMsg:
	ds.l	1
	cnop	0,2
	
; Hier kommt unser Programm
; -------------------------
_main
	move.l	(4).w,a6		; ExecBase sichern
	moveq	#0,d0			; 
	move.w	$14(a6),d0		; Exec-Version
	cmp.w	#39,d0			; 
	bls	_errorcode		; 
	move.l	#$400,d0		; 1 KB Speicher
	move.l	#$10005,d1		; Clear Fast Public
	jsr	-$c6(a6)		; anforden
	cmp.l	#0,d0			; speicher vorhanden
	beq	_errorcode		; nein: abbruch
	jsr	-$84(a6)		; keine Unterbrechung jetzt
	lea	_hardhack(pc),a5	; Zeiger auf die Unterroutine
	jsr	-$1e(a6)		; im Supervisor-Modus ausführen
	jsr	-$8a(a6)		; Unterbrechungen wieder zulassen
	cmp.l	#0,d0			; war die routine erfolgreich
	beq	_noclick		; ja: dann raus hier
	move.l	d0,a1			; Adresse des Speichers
	move.l	#$400,d0		; 1 KB Block
	jsr	-$d2(a6)		; wieder freigeben
_errorcode
	moveq	#5,d0			; Return-Code auf Fehler setzen
	rts				; das war´s

_noclick
	move.l	(4).w,a6		; ExecBase sichern
	jsr	-$29a(a6)		; CreateMsgPort
	move.l	d0,a5			; 
	tst.l	d0			; 
	beq	_blackborder		; 
	move.l	a5,a0			; 
	moveq	#$38,d0			; 
	jsr	-$28e(a6)		; 
	move.l	d0,a3			; 
	tst.l	d0			; 
	beq	_noclick3		; 
	moveq	#3,d7			; 
_noclick1
	lea	_trackdisk_device(pc),a0; 
	move.l	d7,d0			; 
	moveq	#0,d1			; 
	move.l	a3,a1			; 
	move.l	(4).w,a6		; 
	jsr	-$1bc(a6)		; 
	tst.b	d0			; 
	bne	_noclick2		; 
	move.l	$18(a3),a0		; 
	bset	#0,$35(a0)		; 
	move.l	a3,a1			; 
	jsr	-$1c2(a6)		; 
_noclick2
	move.l	d7,d0			; 
	subq.l	#1,d7			; 
	tst.l	d0			; 
	bne	_noclick1		; 
	move.l	a3,a0			; 
	move.l	(4).w,a6		;
	jsr	-$294(a6)		; 
_noclick3
	move.l	a5,a0			; 
	move.l	(4).w,a6		; 
	jsr	-$2a0(a6)		; 

_blackborder
	move.l	(4).w,a6		; 
	lea	_gfxname(pc),a1		; 
	moveq	#39,d0			; 
	jsr	-$228(a6)		; 
	tst.l	d0			; 
	beq	_leave			; 
	move.l	d0,a1			; 
	bset	#5,$1e3(a1)		; 
	jsr	-$19e(a6)		; 
	lea	_intname(pc),a1		; 
	moveq	#36,d0			; 
	jsr	-$228(a6)		; 
	tst.l	d0			; 
	beq	_leave			; 
	move.l	d0,a6			;
	jsr	-$180(a6)		; 
	move.l	a6,a1			; 
	move.l	(4).w,a6		; 
	jsr	-$19e(a6)		; 
_leave
	moveq	#0,d0			; 
	rts				; das war´s

_hardhack
	btst	#2,$129(a6)		; 68030 Prozessor
	beq	_end			; nein: abbruch
	btst	#3,$129(a6)		; 68040 oder besser
	bne	_end			; ja: (leider) auch abbruch
	moveq	#$0f,d5			; SpeedRamsey
	cmp.b	$de0043,d5		; Version G ?
	bne	_end			; nein: dann raus hier
	movec	vbr,d1			; Adresse des VBR nach D1 laden
	cmp.l	#0,d1			; VBR bereits verschoben
	bne	_end			; ja: dann raus hier

	clr.l	d2			; Zähler auf 0 setzen
	move.l	d1,a1			; aktuelle VBR-Adr. nach A1 laden
	move.l	d0,a0			; Zielspeicher für VBR nach A0 laden
_loop
	move.l	(a1)+,(a0)+		; 1KB VBR-Speicher
	add.l	#4,d2			; wird hier
	cmp.l	#$400,d2		; ins FastMem
	bne	_loop			; kopiert
	
	movec	d0,vbr			; VBR-Adr. in neuen Speicher umsetzen
	movec	cacr,d1			; CACR-Register(030) lesen
	bset	#0,d1			; Inst Cache aktivieren
	bset	#4,d1			; Inst Burst aktivieren
	bset	#8,d1			; Data Cache aktivieren
	bset	#12,d1			; Data Burst aktivieren
	movec	d1,cacr			; CACR-Register(030) schreiben
	
	bset	#4,$de0003		; Ramsey auf 60ns schalten
	move.b	#$00,$de0000		; DTACK - FastGary aktivieren
	bset	#1,$bfe001		; Audiofilter/PLED ausschalten
	moveq	#0,d0			; Returncode korrigieren
_end
	rte				; Supervisor-Modus verlassen

_trackdisk_device
	dc.b	`trackdisk.device`,0	; 
	even
_gfxname
	dc.b	`graphics.library`,0	; 
	even
_intname
	dc.b	`intuition.library`,0	;
	even
_one4all
	dc.b	`$VER: one4all 1.1 (12.07.09)`,0	;
	even
```

</details>

---

<sub>Project page last updated / Seite zuletzt aktualisiert: 2026-12-04</sub>
