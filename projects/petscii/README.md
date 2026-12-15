# PETSCII Graphics / PETSCII graphics framework with benchmark

> **EN:** PETSCII Graphics is a test and development framework for pixel graphics routines in BASIC on the Commodore 64. It draws 80 x 50 pixels with the text characters of the C64, loads your own routines as plug-in cores and measures how fast they are.
>
> **DE:** PETSCII Graphics ist ein Test- und Entwicklungsgerüst für Pixelgrafikroutinen in BASIC auf dem Commodore 64. Es zeichnet 80 x 50 Pixel mit den Textzeichen des C64, lädt eigene Routinen als Core und misst, wie schnell sie sind.

## Release Information / Eckdaten

| | |
|---|---|
| **Project start / Projektbeginn** | 2020-09 |
| **First release / Erste Veröffentlichung** | 2020-09-27 (point routine with benchmark / Punktroutine mit Benchmark); framework 2020-12-31 |
| **Latest version / Aktuelle Version** | no version number given; last posted `tutmark.d64` and `cmpmark.prg` (2021-01-01) / keine Versionsnummer angegeben; zuletzt eingestellt `tutmark.d64` und `cmpmark.prg` (2021-01-01) |
| **Also known as / Auch bekannt als** | TUTMARK20 (version of 2020-12-31), CMPMARK (standalone version), PETSCII-Fun (earlier name) / TUTMARK20 (Version vom 2020-12-31), CMPMARK (Standalone-Version), PETSCII-Fun (früherer Name) |
| **Platform / Plattform** | Commodore 64 (BASIC V2), calibrated for a normal, not accelerated C64 / Commodore 64 (BASIC V2), kalibriert für einen normalen, nicht beschleunigten C64 |
| **Type / Art** | Software (BASIC programs, test framework with benchmark) / Software (BASIC-Programme, Testgerüst mit Benchmark) |
| **Status** | Completed (TUTMARK; the test cores are not covered) / Abgeschlossen (TUTMARK; die Test-Cores nicht) |
| **Distribution / Verbreitung** | forum64.de, attachments in two public threads / forum64.de, Anhänge in zwei öffentlichen Threads |
| **License / Lizenz** | Free to use / Frei verwendbar |
| **Related projects / Verwandte Projekte** | – |

<!-- TODO: "PETSCII-Fun" als früheren Namen bestätigen (stammt aus der Zusammenfassung der Anleitung im D64, nicht aus dem Thread). Projektbeginn: Die Übersicht nennt 2021-01, hier steht 2020-09 (Angabe des Autors), die Übersicht muss angepasst werden. -->

---

## English

### Overview

PETSCII Graphics is a test and development framework for pixel graphics routines in BASIC V2 on the Commodore 64. The pixels are drawn with the character set: the 40 x 25 text screen becomes a drawing area of 80 x 50 pixels, because each character stands for 2 x 2 pixels. Your own point routine is plugged in as a core. The framework runs a test, checks that set, clear, invert and read work, and measures the speed.

It started as a small point routine and a BASIC benchmark in a forum thread, and it became a framework with a manual, sources and a standalone version.

### Why it was made

The routine came from a little boredom on holiday. A point routine for 80 x 50 pixels in text mode in BASIC is slow, and the interesting question was how fast it can become. I also wanted to give my son something to program: a line function, circles, the basics. <!-- TODO: Bestätigen, dass dieser Satz so auf die Seite darf (Sohn, ohne Namen). -->

In the thread, this led to a small competition for the fastest BASIC solution, and the benchmark made the results comparable.

### Background

The idea is not new. Forum members pointed to an example in volume 13 of the Commodore book series from 1984, to a point plotter in machine language that was among the first assembler programs on the PET in 1979, and to a way to reach 160 x 100 on the C128 with a special character set.

### Project History

On 27 September 2020, I posted a point routine for the 80 x 50 pixel text mode in the BASIC section of forum64.de, in the thread "80 x 50 Pixel im Textmodus malen", with a BASIC program as an attachment that includes a benchmark (`test.prg`, 9.2 kB). It sets, clears, inverts or reads a pixel with `PX`, `PY` and `PM`. A few minutes later, I added a faster version with nested queries and `ON ... GOTO`, which I called faster by a factor of 6 to 8. A forum user found faulty patterns in every second row, and I debugged the "GOTO monster" on 4 October 2020 (`test.prg`, 5.37 kB).

On 28 September 2020, I suggested a competition for the fastest BASIC code. Forum members posted their own versions. JeeK measured that drawing a coordinate cross became about 12 % faster (5.27 s to 4.63 s), and Neptun posted an even faster version without `IF` queries. On 16 October 2020, I wrote that I was working on a small benchmark with an integrated function test.

On 31 December 2020, I posted TUTMARK20 (`tutmark20.d64`), which needs a good half hour for one run, with cores you can design yourself. On 1 January 2021, I replaced it with a disk image with a detailed manual and added CMPMARK (`cmpmark.prg`, 24.9 kB) as a standalone version for just watching it. On 2 January 2021, I posted the sources of two cores: "Testcore1", the clear but slow first version of the point routine, had a net running time of 41 min 14.4 s, and "Testcore2", the less clear but faster "jumpmonster" with `ON ... GOTO`, had 11 min 1.1 s.

On 3 January 2021, I announced the comparison program in the assembler section as a universal PETSCII test program and invited contributions in machine language. <!-- TODO: Gab es später Assembler-Cores (von dir oder anderen)? Was passierte nach 2021-01-03? -->

### Technical Description

The text screen at address 1024 holds 40 x 25 characters. Each character stands for 2 x 2 pixels. The 16 block characters with screen codes 32, 126, 124, 226, 123, 97, 255, 236, 108, 127, 225, 251, 98, 252, 254 and 160 cover every combination of the four pixels. The point routine reads the code at the position, decodes the four pixel states, changes one of them and writes the matching code back. This is read from the code in the thread.

<details>
<summary>Character table / Zeichentabelle (read from the code in the thread)</summary>

The pixels are in the order top left (TL), top right (TR), bottom left (BL) and bottom right (BR). 1 means set.

| Screen code | TL | TR | BL | BR |
|---:|:-:|:-:|:-:|:-:|
| 32 | 0 | 0 | 0 | 0 |
| 126 | 1 | 0 | 0 | 0 |
| 124 | 0 | 1 | 0 | 0 |
| 226 | 1 | 1 | 0 | 0 |
| 123 | 0 | 0 | 1 | 0 |
| 97 | 1 | 0 | 1 | 0 |
| 255 | 0 | 1 | 1 | 0 |
| 236 | 1 | 1 | 1 | 0 |
| 108 | 0 | 0 | 0 | 1 |
| 127 | 1 | 0 | 0 | 1 |
| 225 | 0 | 1 | 0 | 1 |
| 251 | 1 | 1 | 0 | 1 |
| 98 | 0 | 0 | 1 | 1 |
| 252 | 1 | 0 | 1 | 1 |
| 254 | 0 | 1 | 1 | 1 |
| 160 | 1 | 1 | 1 | 1 |

</details>

A core is a BASIC subroutine with two parts:

```basic
10000 REM INIT
11000 REM DRAW PX,PY,PM
```

**`INIT`:** the test program calls it with `GOSUB 10000` and passes no parameters. You can build jump tables, machine code or `DATA` sections in it. The program makes sure that the `DATA` pointer of `READ` points to the start of this subroutine. The first thing in `INIT` should be a `PRINT` with the version number or other information about your routine.

**`DRAW`:** the test program calls it with `GOSUB 11000`, after setting `PX` (0 to 79), `PY` (0 to 49) and `PM`:

| `PM` | Function |
|---:|---|
| `0` | clear pixel |
| `1` | set pixel |
| `2` | invert pixel |
| `3` | read pixel (result in `PM`: 0 = no pixel, 1 = pixel set) |

If `PX` or `PY` is outside of the area, the routine returns without changing anything, and a read then leaves `PM` at 3. The clipping test of the test program checks this.

Inside the subroutine, you can use your own variables and arrays. Apart from `PX`, `PY` and `PM`, the main program does not touch the internal variables of your routine. The program reserves variables and arrays with names that begin with `P`.

The test program is called TUTMARK ("the PETSCII benchmark" in its listing) and was created in December 2020. The name comes from "TRUMPETSCII Unterroutinen Testprogramm" (subroutine test program), which gives TUT, and from "Benchmark", which gives MARK. TRUMPETSCII is a pun on Donald Trump, who is drawn at the end of the benchmark, and PETSCII. It measures the running time of your subroutine and the number of graphics operations per second. It works through these steps:

1. It asks for the file name of your core, loads it from the disk (device 8) into memory in front of the program, links both (code merge) and restarts itself. The loader is removed in this step, so the finished program can be saved and compiled with the point routine built in. <!-- aus den REM-Zeilen und dem Code abgelesen -->
2. It asks whether to calibrate (about 5 minutes). Without calibration, it uses a built-in reference time.
3. It shows an intro screen and calls your `INIT`, so that your `PRINT` text appears there.
4. Tests 1/5 to 4/5 try clear, set, invert and read on all 16 characters and all four pixels and compare the result with the expected one. Errors are marked on the screen.
5. Test 5/5, the clipping test, sets pixels in the corners and reads inside and outside of the area.
6. The workload paints a drawing with your point routine: lines for a scene with ship, sun, clouds, birds, island, jetty, house and tree, a Game Boy with the words "Nintendo" and "Tetris" from `DATA` bits, and a portrait of Donald Trump with a speech bubble and texts about the US election of 2020.
7. The result screen shows the total time, the reference time and the net time of your program ("Dein PRG").

You can print the number of graphics operations per second at the end with `? GIPS`. The constant 4572 in the listing is the total number of graphics operations in the benchmark. Divided by the net time in seconds, which is the time that only the graphics routine needs, it gives the number of graphics operations that a core handles per second. The higher the value, the faster the core.

The reference time is the running time of the test program without your drawing routine, and it is subtracted from the measured total time. It is pre-calibrated for a normal, not accelerated C64: the built-in value is 18526 clock ticks, about 5 min 8.8 s. The clock counts in 60ths of a second on PAL and NTSC alike. In calibration mode, the program skips your drawing routine, measures its own running time and keeps the value for the second run. On a tuned or accelerated C64, the calibration has to be done again.

<!-- TODO: Dieser Abschnitt beruht auf dem Listing von TUTMARK20, den Test-Cores und einer Zusammenfassung der Anleitung im D64. Gegen das Original prüfen: Einsprungadressen für Assembler, Bedeutung von "P" bei den reservierten Variablen, Dateinamen im D64. -->

### Features

- Pixel graphics with 80 x 50 points in the C64 text mode, drawn with 16 block characters
- A point routine with the modes clear, set, invert and read
- Plug-in cores: your own routine can be written in BASIC, with machine code or `DATA` sections in `INIT`
- Benchmark with function tests, a clipping test and a drawing workload, measuring the net running time and the graphics operations per second (`GIPS`)
- Standalone version `CMPMARK` for just watching the result
- Disk image with manual and sources of the test cores

### Requirements

- Commodore 64 or an emulator, with a disk drive (device 8) for the disk image
- BASIC V2
- A normal, not accelerated C64, or a new calibration
- Time: one run of a slow core takes a good half hour (the net running time of "Testcore1" was 41 min 14.4 s, plus about 5 minutes for the program itself)

### Installation and Usage

The way to a finished test is:

1. Copy an existing test core as a template.
2. Adapt the core to your own graphics routine.
3. Set up the initialisation at line `10000`.
4. Set up the drawing routine at line `11000`.
5. Save the core on the disk.
6. Merge the core with the test program.
7. Start the test run.
8. Save the finished test object with the embedded graphics code.

After merging, the service and test routines are removed. The resulting test object can be used again for other tests, for example for compiling.

<!-- TODO: Dateinamen und genauer Ablauf im D64 (welches Programm lädt/merged die Cores?). -->

### Known Limitations

- One run takes a long time: the net running time was about 11 minutes for the faster and over 40 minutes for the slower test core, plus about 5 minutes for the program itself. It is calibrated for an unaccelerated C64.
- The first fast version of the point routine had faulty patterns in every second row. This was fixed on 2020-10-04.
- Tested systems: *zu ergänzen / to be added*

### Version History

| Version | Date | Notes |
|---------|------|-------|
| no number given | 2020-09-27 | Point routine with BASIC benchmark `test.prg` (9.2 kB); a faster version with a factor of 6 to 8 follows the same day |
| no number given | 2020-10-04 | Debugged `test.prg` (5.37 kB) |
| TUTMARK20 | 2020-12-31 | `tutmark20.d64` (174.85 kB) |
| TUTMARK | 2021-01-01 | `tutmark.d64` (174.85 kB) with manual and sources, replaces `tutmark20.d64`; `cmpmark.prg` (24.9 kB) as standalone version |
| – | 2021-01-02 | Sources of the cores "Testcore1" (net 41 min 14.4 s) and "Testcore2" (net 11 min 1.1 s) |

---

## Deutsch

### Übersicht

PETSCII Graphics ist ein Test- und Entwicklungsgerüst für Pixelgrafikroutinen in BASIC V2 auf dem Commodore 64. Die Pixel werden mit dem Zeichensatz gezeichnet: Der Textbildschirm mit 40 x 25 Zeichen wird zu einer Zeichenfläche mit 80 x 50 Pixeln, weil jedes Zeichen 2 x 2 Pixel darstellt. Die eigene Punktroutine wird als Core eingesteckt. Das Gerüst führt einen Test aus, prüft, dass Setzen, Löschen, Invertieren und Abfragen funktionieren, und misst die Geschwindigkeit.

Es begann als kleine Punktroutine mit einem BASIC-Benchmark in einem Forenthread und wurde zu einem Gerüst mit Anleitung, Quelltexten und einer Standalone-Version.

### Warum es entstand

Die Routine entstand aus einer kleinen Langeweile im Urlaub. Eine Punktroutine für 80 x 50 Pixel im Textmodus ist in BASIC langsam, und die spannende Frage war, wie schnell sie werden kann. Außerdem wollte ich meinem Sohn etwas zum Programmieren in die Hand geben: eine Linienfunktion, Kreise, die Basics. <!-- TODO: Bestätigen, dass dieser Satz so auf die Seite darf (Sohn, ohne Namen). -->

Im Thread wurde daraus ein kleiner Wettbewerb um den schnellsten BASIC-Code, und der Benchmark machte die Ergebnisse vergleichbar.

### Hintergrund

Die Idee ist nicht neu. Forenmitglieder verwiesen auf ein Beispiel in Band 13 der Commodore-Sachbuchreihe von 1984, auf einen Punktplotter in Maschinensprache, der 1979 zu den ersten Assemblerprogrammen auf dem PET gehörte, und auf eine Möglichkeit, auf dem C128 mit einem besonderen Zeichensatz 160 x 100 zu erreichen.

### Projektgeschichte

Am 27. September 2020 habe ich im BASIC-Bereich von forum64.de im Thread „80 x 50 Pixel im Textmodus malen“ eine Punktroutine für den Textmodus mit 80 x 50 Pixeln eingestellt, mit einem BASIC-Programm samt Benchmark als Anhang (`test.prg`, 9,2 kB). Sie setzt, löscht, invertiert oder liest einen Pixel mit `PX`, `PY` und `PM`. Wenige Minuten später habe ich eine schnellere Version mit geschachtelten Abfragen und `ON ... GOTO` ergänzt, die ich als um den Faktor 6 bis 8 schneller bezeichnet habe. Ein Forennutzer fand fehlerhafte Muster in jeder zweiten Zeile, und am 4. Oktober 2020 habe ich mein „GOTO-Monster“ debuggt (`test.prg`, 5,37 kB).

Am 28. September 2020 habe ich einen Wettbewerb um den schnellsten BASIC-Code vorgeschlagen. Forenmitglieder stellten eigene Versionen ein. JeeK maß, dass das Zeichnen eines Koordinatenkreuzes etwa 12 % schneller wurde (5,27 s auf 4,63 s), und Neptun stellte eine noch schnellere Version ohne `IF`-Abfragen ein. Am 16. Oktober 2020 schrieb ich, dass ich an einem kleinen Benchmark mit integriertem Funktionstest arbeite.

Am 31. Dezember 2020 habe ich TUTMARK20 (`tutmark20.d64`) eingestellt, das für einen Lauf gut eine halbe Stunde braucht, mit Cores, die man selbst entwerfen kann. Am 1. Januar 2021 habe ich es durch ein Diskimage mit ausführlicher Anleitung ersetzt und CMPMARK (`cmpmark.prg`, 24,9 kB) als Standalone-Version zum bloßen Anschauen ergänzt. Am 2. Januar 2021 habe ich die Quelltexte zweier Cores eingestellt: „Testcore1“, die übersichtliche, aber langsame erste Version der Punktroutine, hatte eine Netto-Laufzeit von 41 Min. 14,4 Sek., und „Testcore2“, das unübersichtlichere, aber schnellere „Jumpmonster“ mit `ON ... GOTO`, hatte 11 Min. 1,1 Sek.

Am 3. Januar 2021 habe ich das Vergleichsprogramm im Assembler-Bereich als universelles PETSCII-Testprogramm angekündigt und zu Beiträgen in Maschinensprache eingeladen. <!-- TODO: Gab es später Assembler-Cores (von dir oder anderen)? Was passierte nach 2021-01-03? -->

### Technische Beschreibung

Der Textbildschirm bei Adresse 1024 enthält 40 x 25 Zeichen. Jedes Zeichen steht für 2 x 2 Pixel. Die 16 Blockzeichen mit den Bildschirmcodes 32, 126, 124, 226, 123, 97, 255, 236, 108, 127, 225, 251, 98, 252, 254 und 160 decken jede Kombination der vier Pixel ab. Die Punktroutine liest den Code an der Position, entschlüsselt die vier Pixelzustände, ändert einen davon und schreibt den passenden Code zurück. Das habe ich aus dem Code im Thread abgelesen.

<details>
<summary>Zeichentabelle / Character table (aus dem Code im Thread abgelesen)</summary>

Die Pixel stehen in der Reihenfolge oben links (TL), oben rechts (TR), unten links (BL) und unten rechts (BR). 1 bedeutet gesetzt.

| Bildschirmcode | TL | TR | BL | BR |
|---:|:-:|:-:|:-:|:-:|
| 32 | 0 | 0 | 0 | 0 |
| 126 | 1 | 0 | 0 | 0 |
| 124 | 0 | 1 | 0 | 0 |
| 226 | 1 | 1 | 0 | 0 |
| 123 | 0 | 0 | 1 | 0 |
| 97 | 1 | 0 | 1 | 0 |
| 255 | 0 | 1 | 1 | 0 |
| 236 | 1 | 1 | 1 | 0 |
| 108 | 0 | 0 | 0 | 1 |
| 127 | 1 | 0 | 0 | 1 |
| 225 | 0 | 1 | 0 | 1 |
| 251 | 1 | 1 | 0 | 1 |
| 98 | 0 | 0 | 1 | 1 |
| 252 | 1 | 0 | 1 | 1 |
| 254 | 0 | 1 | 1 | 1 |
| 160 | 1 | 1 | 1 | 1 |

</details>

Ein Core ist ein BASIC-Unterprogramm mit zwei Teilen:

```basic
10000 REM INIT
11000 REM DRAW PX,PY,PM
```

**`INIT`:** Das Testprogramm ruft es mit `GOSUB 10000` auf und übergibt keine Parameter. Darin lassen sich Sprungtabellen, Maschinencode oder `DATA`-Abschnitte aufbauen. Das Programm sorgt dafür, dass der `DATA`-Zeiger von `READ` auf den Anfang dieses Unterprogramms zeigt. Am Anfang von `INIT` sollte eine `PRINT`-Ausgabe mit der Versionsnummer oder anderen Informationen zur eigenen Routine stehen.

**`DRAW`:** Das Testprogramm ruft es mit `GOSUB 11000` auf, nachdem es `PX` (0 bis 79), `PY` (0 bis 49) und `PM` gesetzt hat:

| `PM` | Funktion |
|---:|---|
| `0` | Pixel löschen |
| `1` | Pixel setzen |
| `2` | Pixel invertieren |
| `3` | Pixel abfragen (Ergebnis in `PM`: 0 = kein Pixel, 1 = Pixel gesetzt) |

Liegt `PX` oder `PY` außerhalb des Bereichs, kehrt die Routine zurück, ohne etwas zu ändern, und eine Abfrage lässt `PM` dann bei 3. Der Clipping-Test des Testprogramms prüft das.

Innerhalb des Unterprogramms dürfen eigene Variablen und Arrays verwendet werden. Abgesehen von `PX`, `PY` und `PM` greift das Hauptprogramm nicht auf die internen Variablen der Routine zu. Das Programm reserviert Variablen und Arrays, deren Namen mit `P` beginnen.

Das Testprogramm heißt TUTMARK („der PETSCII-Benchmark“ in seinem Listing) und entstand im Dezember 2020. Der Name kommt von „TRUMPETSCII Unterroutinen Testprogramm“, was TUT ergibt, und von „Benchmark“, was MARK ergibt. TRUMPETSCII ist ein Wortspiel aus Donald Trump, der am Ende des Benchmarks gemalt wird, und PETSCII. Es misst die Laufzeit des Unterprogramms und die Anzahl der Grafikoperationen pro Sekunde. Es arbeitet diese Schritte ab:

1. Es fragt nach dem Dateinamen des Cores, lädt ihn von der Diskette (Gerät 8) im Speicher vor das Programm, verknüpft beides (Code-Merge) und startet sich neu. Dabei wird die Laderoutine entfernt, sodass sich das fertige Programm mit eingebauter Punktroutine speichern und kompilieren lässt. <!-- aus den REM-Zeilen und dem Code abgelesen -->
2. Es fragt, ob kalibriert werden soll (etwa 5 Minuten). Ohne Kalibrierung verwendet es eine eingebaute Referenzzeit.
3. Es zeigt einen Intro-Bildschirm und ruft `INIT` auf, sodass dort der `PRINT`-Text des Cores erscheint.
4. Die Tests 1/5 bis 4/5 probieren Löschen, Setzen, Invertieren und Abfragen an allen 16 Zeichen und allen vier Pixeln aus und vergleichen das Ergebnis mit dem erwarteten. Fehler werden auf dem Bildschirm markiert.
5. Test 5/5, der Clipping-Test, setzt Pixel in den Ecken und fragt innerhalb und außerhalb des Bereichs ab.
6. Die Arbeitslast malt mit der Punktroutine ein Bild: Linien für eine Szene mit Schiff, Sonne, Wolken, Vögeln, Insel, Steg, Haus und Baum, ein Game Boy mit den Wörtern „Nintendo“ und „Tetris“ aus `DATA`-Bits und ein Porträt von Donald Trump mit Sprechblase und Texten zur US-Wahl 2020.
7. Der Ergebnisbildschirm zeigt die Gesamtzeit, die Referenzzeit und die Nettozeit des eigenen Programms („Dein PRG“).

Die Anzahl der Grafikoperationen pro Sekunde lässt sich am Ende mit `? GIPS` ausgeben. Die Konstante 4572 im Listing ist die Gesamtzahl der Grafikoperationen im Benchmark. Geteilt durch die Nettozeit in Sekunden, also die Zeit, die nur die Grafikroutine braucht, ergibt sie die Anzahl der Grafikoperationen, die ein Core pro Sekunde abarbeitet. Je höher der Wert, desto schneller ist der Core.

Die Referenzzeit ist die Laufzeit des Testprogramms ohne die eigene Zeichenroutine und wird von der gemessenen Gesamtzeit abgezogen. Sie ist für einen normalen, nicht beschleunigten C64 vorkalibriert: Der eingebaute Wert beträgt 18526 Takte der Systemuhr, etwa 5 Min. 8,8 Sek. Die Uhr zählt auf PAL und NTSC gleichermaßen in 60stel Sekunden. Im Kalibrierungsmodus überspringt das Programm die eigene Zeichenroutine, misst seine eigene Laufzeit und behält den Wert für den zweiten Lauf. Bei einem getunten oder beschleunigten C64 muss die Kalibrierung neu gemacht werden.


### Funktionen

- Pixelgrafik mit 80 x 50 Punkten im C64-Textmodus, gezeichnet mit 16 Blockzeichen
- Eine Punktroutine mit den Modi Löschen, Setzen, Invertieren und Abfragen
- Einsteckbare Cores: Die eigene Routine kann in BASIC geschrieben sein, mit Maschinencode oder `DATA`-Abschnitten in `INIT`
- Benchmark mit Funktionstests, Clipping-Test und Zeichenlast, der die Netto-Laufzeit und die Grafikoperationen pro Sekunde (`GIPS`) misst
- Standalone-Version `CMPMARK` zum bloßen Anschauen des Ergebnisses
- Diskimage mit Anleitung und den Quelltexten der Test-Cores

### Voraussetzungen

- Commodore 64 oder ein Emulator, mit Diskettenlaufwerk (Gerät 8) für das Diskimage
- BASIC V2
- Ein normaler, nicht beschleunigter C64, oder eine neue Kalibrierung
- Zeit: Ein Lauf eines langsamen Cores dauert gut eine halbe Stunde (die Netto-Laufzeit von „Testcore1“ war 41 Min. 14,4 Sek., dazu kommen etwa 5 Minuten für das Programm selbst)

### Installation und Verwendung

Der Weg zu einem fertigen Test ist:

1. Einen vorhandenen Test-Core als Vorlage kopieren.
2. Den Core an die eigene Grafikroutine anpassen.
3. Die Initialisierung bei Zeile `10000` einrichten.
4. Die Zeichenroutine bei Zeile `11000` einrichten.
5. Den Core auf der Diskette speichern.
6. Den Core mit dem Testprogramm zusammenführen.
7. Den Testlauf starten.
8. Das fertige Testobjekt mit eingebettetem Grafikcode speichern.

Nach dem Zusammenführen werden die Service- und Testroutinen entfernt. Das entstandene Testobjekt lässt sich für andere Tests wieder verwenden, zum Beispiel zum Kompilieren.

<!-- TODO: Dateinamen und genauer Ablauf im D64 (welches Programm lädt/merged die Cores?). -->

### Bekannte Einschränkungen

- Ein Lauf dauert lange: Die Netto-Laufzeit lag bei etwa 11 Minuten für den schnelleren und über 40 Minuten für den langsameren Test-Core, dazu kommen etwa 5 Minuten für das Programm selbst. Er ist für einen unbeschleunigten C64 kalibriert.
- Die erste schnelle Version der Punktroutine hatte fehlerhafte Muster in jeder zweiten Zeile. Das wurde am 2020-10-04 behoben.
- Getestete Systeme: *zu ergänzen / to be added*

### Versionsgeschichte

| Version | Datum | Beschreibung |
|---------|-------|--------------|
| keine Nummer angegeben | 2020-09-27 | Punktroutine mit BASIC-Benchmark `test.prg` (9,2 kB); am selben Tag folgt eine schnellere Version mit Faktor 6 bis 8 |
| keine Nummer angegeben | 2020-10-04 | Debuggtes `test.prg` (5,37 kB) |
| TUTMARK20 | 2020-12-31 | `tutmark20.d64` (174,85 kB) |
| TUTMARK | 2021-01-01 | `tutmark.d64` (174,85 kB) mit Anleitung und Quelltexten, ersetzt `tutmark20.d64`; `cmpmark.prg` (24,9 kB) als Standalone-Version |
| – | 2021-01-02 | Quelltexte der Cores „Testcore1“ (netto 41 Min. 14,4 Sek.) und „Testcore2“ (netto 11 Min. 1,1 Sek.) |

---

## Source Code / Quelltexte

**EN:** The source of the test program TUTMARK20 and of the two test cores, as posted in the forum thread (the cores on 2021-01-02). The cores follow the core layout described above: `INIT` at line `10000`, `DRAW` at line `11000`. The listings are unchanged. TUTMARK20 is shown as a text listing with `petcat`-style codes such as `{clr}` and `{A6}` for the PETSCII control and graphics characters. The cores are in the lower-case spelling of the forum posts.

**DE:** Der Quelltext des Testprogramms TUTMARK20 und der beiden Test-Cores, wie sie im Forenthread eingestellt wurden (die Cores am 2021-01-02). Die Cores folgen dem oben beschriebenen Core-Aufbau: `INIT` bei Zeile `10000`, `DRAW` bei Zeile `11000`. Die Listings sind unverändert. TUTMARK20 steht als Textlisting mit Codes im `petcat`-Stil, etwa `{clr}` und `{A6}` für die PETSCII-Steuer- und Grafikzeichen. Die Cores stehen in der Kleinschreibung der Forenbeiträge.

<details>
<summary>TUTMARK20 &ndash; test program / Testprogramm (<code>tutmark20.prg</code>, 812 lines / Zeilen)</summary>

The benchmark itself: loader and code merge (lines 500&ndash;880), intro and colour fade, the function tests 1/5 to 4/5, the clipping test 5/5, the drawing workload, and the result screen. The core is called through `GOSUB 10000` (`INIT`) and, via line `9990`, `GOTO 11000` (`DRAW`). The reference time is set in line `650` (`TK = 18526`), and the number of graphics operations is in line `9959` (`4572`). / Der Benchmark selbst: Lader und Code-Merge (Zeilen 500&ndash;880), Intro mit Farbverlauf, die Funktionstests 1/5 bis 4/5, der Clipping-Test 5/5, die Zeichenlast und der Ergebnisbildschirm. Der Core wird mit `GOSUB 10000` (`INIT`) und über Zeile `9990` mit `GOTO 11000` (`DRAW`) aufgerufen. Die Referenzzeit steht in Zeile `650` (`TK = 18526`), die Anzahl der Grafikoperationen in Zeile `9959` (`4572`).

```basic
500 RESTORE : CLR : POKE 646, PEEK(53281) - 239 : PRINT "{clr}"; : REM  - = EASTEREGG AT 840 = -
510 PRINT "TUTMARK20" : PRINT "=========" : PRINT
520 PRINT "BITTE NAMEN DER UNTERROUTINE"
530 INPUT "FILENAME";A$
540 IF   PEEK(45) < 2  THEN   LET  B = PEEK(46) - 1 : GOTO  560
550 LET  B = PEEK(46)
560 LET  A = PEEK(45) - 2 : POKE 646, PEEK(53281)
570 PRINT "{clr}{down}" : PRINT "POKE43,";A;":POKE44,";B;"{down}{down}"
580 PRINT "LOAD"; CHR$(34);A$; CHR$(34);",8"
590 PRINT "{down}{down}{down}{down}Po43,1:Po44,8:Cl:IFPe(1344)<>63THEN?{down}{down}" : PRINT "RUN" : PRINT "RUN610"
600 PRINT "{home}"; : POKE 198,4 : POKE 631,13 : POKE 632,13 : POKE 633,13 : POKE 634,13 : END
610 REM  =WIEDEREINSTIEG NACH CODEMERGE!=
620 POKE 646, PEEK(53281) - 239 : PRINT "{down}{down}KALIBRIEREN? (CA. 5 MINUTEN) J/N?"
630 GET  A$ : IF  A$ = ""  THEN  630
640 IF  A$ = "J"  THEN  660
650 LET  TK = 18526
660 REM   ##############################
670 REM     LADEROUTINE WIRD GELOESCHT
680 REM   ##############################
690 REM     WIRD DAS PROGRAMM NACH DER
700 REM   AUSFUEHRUNG GESPEICHERT,IST ES
710 REM   MIT PIXELROUTINE COMPILIERBAR!
720 REM   ##############################
730 LET  A = 990 : POKE 646, PEEK(53281)
740 PRINT "{clr}{down}{down}POKE198,3:POKE631,13:POKE632,13:POKE633,13:";
750 PRINT "?"; CHR$(34);"{down}{down}"; CHR$(34);";A;"; CHR$(34);"{up}{up}{up}"; CHR$(34);":";
760 PRINT "?"; CHR$(34);"{down}{down}{down}{right}{right}{right}{right}{right}"; CHR$(34);";A;"; CHR$(34);"{up}{up}{up}{up}"; CHR$(34);"
770 PRINT "{down}{down}{down}LETA=      -10:IF A>490THENPRINT"; CHR$(34);"{home}"; CHR$(34);";"
780 PRINT "{down}{down}RESTORE:CLR:LET TK=";TK;":GOTO 1000"
790 PRINT "{down}{down}"; : POKE 646, PEEK(53281) - 239 : PRINT "       PROGRAMM WIRD AUFGERAEUMT."
800 PRINT "     LADEROUTINEN WERDEN GELOESCHT."
810 PRINT "TEST- UND MALROUTINEN WERDEN VERKNUEPFT.            -=BITTE WARTEN=-"
820 POKE 646, PEEK(53281) : POKE 198,1 : POKE 631,13 : PRINT "{home}"; : END
830 REM   ##############################
840 REM   ZUM ENDE CURSOR 25RECHTS 9HOCH
850 REM   ##############################
860 REM   MIT 'PRINT GIPS' KANN MAN SICH
870 REM   AM ENDE DIE ANZAHL DER GRAFIK-
880 REM   OPERATIONEN PRO SEK. ANSCHAUEN
1000 REM  ##############################
1001 REM  TUTMARK,DER PETSCII BENCHMARK!
1002 REM    VON ANDRE 'RATTE' PFEIFFER
1003 REM   WWW.A1K.ORG / WWW.FORUM64.DE
1004 REM  ##############################
1005 POKE 646, PEEK(53281) - 239 : REM  LET TK=18526
1006 REM  ******************************
1007 REM   TK IST DIE REFERENZLAUFZEIT            IN BASIC,OHNE WIRD KALIBRIERT
1008 REM ********************************
1010 IF TK = 0 THEN LET KA = 1 : PRINT "{home}{down}{down}{down}{down}{down}{down}{down}{down}{down}{down}{down}{down}{right}{right}{right}{right}{right}{right}{right}-= CA 5MIN KALIBRIERUNG =-";
1020 LET  R = 55296 : LET  D = 1024 : LET  C = PEEK(53280) : LET  E = D + 999 : LET  P = R + 999
1030 FOR  A = 38 TO 0  STEP - 2 : FOR  B = 0 TO 24
1040 LET S = (B * 40) + A
1050 POKE R + S,C : POKE D + S,160 : POKE P - S,C : POKE E - S,160
1060 NEXT : NEXT : POKE 646,C : POKE 53281,C : PRINT "{clr}";
1070 LET  C = C - 240 : IF  KA = 1  THEN   POKE 53265, PEEK(53265) AND  239
1080 IF  KA = 2  THEN   POKE 53265, PEEK(53265) OR  16
1100 REM  ** COLOR FADE **
1110 IF  C =  7  THEN   LET  C =  1
1120 IF  C = 13  THEN   LET  C =  1
1130 IF  C = 10  THEN   LET  C =  1
1140 IF  C =  3  THEN   LET  C =  1
1150 IF  C = 15  THEN   LET  C =  1
1160 IF  C =  5  THEN   LET  C = 13
1170 IF  C =  2  THEN   LET  C = 10
1180 IF  C =  8  THEN   LET  C = 10
1190 IF  C = 14  THEN   LET  C =  3
1200 IF  C = 12  THEN   LET  C = 15
1210 IF  C =  9  THEN   LET  C =  8
1220 IF  C =  6  THEN   LET  C = 14
1230 IF  C =  4  THEN   LET  C = 14
1240 IF  C = 11  THEN   LET  C = 12
1250 IF  C =  0  THEN   LET  C = 11
1260 POKE 53280,C : POKE 53281,C
1270 FOR  A = 0 TO 50 : NEXT
1280 IF  C = 1  THEN  1300
1290 GOTO  1100
1300 IF  C = 11  THEN   POKE 53281,0 : GOTO  1360
1310 IF  C = 12  THEN   LET  C = 11
1320 IF  C = 15  THEN   LET  C = 12 : POKE 53280,12
1330 IF  C =  1  THEN   LET  C = 15 : POKE 53280,15
1340 POKE 53281,C : IF KA = 1 THEN POKE 53280,4
1350 FOR  A = 0 TO 50 : NEXT : GOTO  1300
1360 POKE 646,0 : PRINT "{clr}";
1370 IF  KA = 2  THEN   PRINT "         * KALIBRIERTER MODUS *" : LET  KA = 0 : GOTO 1420
1400 REM  ** INSTRUCTIONS **
1410 PRINT "                                        ";
1420 PRINT " TRUMPETSCII UNTERROUTINEN TESTPROGRAMM ";
1430 PRINT "                                        ";
1440 PRINT " ====================================== ";
1450 PRINT "                                        ";
1460 PRINT " PRUEFROUTINE UND ZEITMESSUNG FUER C=64 ";
1470 PRINT " PETSCII MALROUTINE IN 80X50 AUFLOESUNG ";
1480 PRINT "                                        ";
1490 PRINT " PRUEFPROGRAMM ERSTELLT IM DEZ.2020 VON ";
1500 PRINT " ANDRE 'RATTE' PFEIFFER (A1K & FORUM64) ";
1510 PRINT "                                        ";
1520 PRINT " ====================================== ";
1530 PRINT "                                        ";
1540 PRINT " DAS PROGRAMM BEARBEITET   {A6}{A6}{A6}{A6}{A6}{A6}{A6}{A6}{A6}{A6}{A6}{A6} ";
1550 PRINT " EINEN DREISTUFIGEN CODE   {A6} LAUFZEIT {A6} ";
1560 PRINT " UND ERMITTELT DABEI DIE   {A6}{A6}{A6}{A6}{A6}{A6}{A6}{A6}{A6}{A6}{A6}{A6} ";
1570 PRINT " NETTO-LAUFZEIT FUER DIE   {A6} MM:SS.SS {A6} ";
1580 PRINT " GRAFISCHEN SUBROUTINEN.   {A6}{A6}{A6}{A6}{A6}{A6}{A6}{A6}{A6}{A6}{A6}{A6} ";
1590 PRINT "                                        ";
1600 PRINT " DIE LAUFZEIT VOM TESTPROGRAMM WIRD VON ";
1610 PRINT " DER GESAMTEN GEMESSENEN ZEIT ABGEZOGEN ";
1620 PRINT "                                        ";
1630 PRINT " ====================================== ";
1640 PRINT "                                        ";
1650 R = 55296 : FOR A = 0 TO 919
1660 POKE R + A + 6,9 : POKE R + A + 5,8 : POKE R + A + 4,7 : POKE R + A + 3,1 : READ B
1670 POKE R + A + 2,15 : POKE R + A + 1,12 : POKE R + A,11 : READ B : NEXT : FOR A = 0 TO 262 : READ B : NEXT A
1680 PRINT "{home}{down}{down}{down}{down}{down}{down}{down}{down}{down}{down}{down}{down}{down}{down}{down}{down}{down}{down}{down}{down}{down}{down}{down}{right}{right}{right}{right}{right}{right}{right}{right}"; : POKE 646,2 : GOSUB  10000 : RESTORE
1690 PRINT "{home}{down}{down}{down}{down}{down}{down}{down}{down}{down}{down}{down}{down}{down}{down}{down}{down}{down}{down}{down}{down}{down}{down}{down}{down}"; : FOR  A = 0 TO 1000 : NEXT : POKE 646,3
1700 PRINT " TASTENDRUCK UM DAS PROGRAMM ZU STARTEN"; : IF  KA = 1  THEN  1720
1710 GET  A$ : IF  A$ = ""  THEN  1710
1720 LET  TI$ = "000000"
2000 REM  ** 1/5 GFX SUBSYSTEM TEST **
2010 POKE 53281,0 : POKE 646,11
2020 PRINT "{clr}{down} 1/5       GFX SUBSYSTEM TEST{down}"
2030 PRINT " CLR-TEST  SET-TEST  INV-TEST  GET-TEST"
2040 PRINT "----------------------------------------";
2050 PRINT "  +{BE}-> =    +{BE}->{BE}=    +{BE}->{BE}=    +{BE}->0= "
2060 PRINT "  +{BC}-> =    +{BC}->{BC}=    +{BC}->{BC}=    +{BC}->0= "
2070 PRINT "  +{BB}-> =    +{BB}->{BB}=    +{BB}->{BB}=    +{BB}->0= "
2080 PRINT "  +{AC}-> =    +{AC}->{AC}=    +{AC}->{AC}=    +{AC}->0= "
2090 PRINT
2100 PRINT " {BE}+{BE}-> ={BE}  {BE}+{BE}->{BE}={BE}  {BE}+{BE}-> ={BE}  {BE}+{BE}->1={BE}"
2110 PRINT " {BE}+{BC}->{BE}={BE}  {BE}+{BC}->{rvson}{A2}{rvsoff}={BE}  {BE}+{BC}->{rvson}{A2}{rvsoff}={BE}  {BE}+{BC}->0={BE}"
2120 PRINT " {BE}+{BB}->{BE}={BE}  {BE}+{BB}->{A1}={BE}  {BE}+{BB}->{A1}={BE}  {BE}+{BB}->0={BE}"
2130 PRINT " {BE}+{AC}->{BE}={BE}  {BE}+{AC}->{BF}={BE}  {BE}+{AC}->{BF}={BE}  {BE}+{AC}->0={BE}"
2140 PRINT
2150 PRINT " {BC}+{BE}->{BC}={BC}  {BC}+{BE}->{rvson}{A2}{rvsoff}={BC}  {BC}+{BE}->{rvson}{A2}{rvsoff}={BC}  {BC}+{BE}->0={BC}"
2160 PRINT " {BC}+{BC}-> ={BC}  {BC}+{BC}->{BC}={BC}  {BC}+{BC}-> ={BC}  {BC}+{BC}->1={BC}"
2170 PRINT " {BC}+{BB}->{BC}={BC}  {BC}+{BB}->{rvson}{BF}{rvsoff}={BC}  {BC}+{BB}->{rvson}{BF}{rvsoff}={BC}  {BC}+{BB}->0={BC}"
2180 PRINT " {BC}+{AC}->{BC}={BC}  {BC}+{AC}->{rvson}{A1}{rvsoff}={BC}  {BC}+{AC}->{rvson}{A1}{rvsoff}={BC}  {BC}+{AC}->0={BC}"
2190 PRINT
2200 PRINT " {rvson}{A2}{rvsoff}+{BE}->{BC}={rvson}{A2}{rvsoff}  {rvson}{A2}{rvsoff}+{BE}->{rvson}{A2}{rvsoff}={rvson}{A2}{rvsoff}  {rvson}{A2}{rvsoff}+{BE}->{BC}={rvson}{A2}{rvsoff}  {rvson}{A2}{rvsoff}+{BE}->1={rvson}{A2}{rvsoff}"
2210 PRINT " {rvson}{A2}{rvsoff}+{BC}->{BE}={rvson}{A2}{rvsoff}  {rvson}{A2}{rvsoff}+{BC}->{rvson}{A2}{rvsoff}={rvson}{A2}{rvsoff}  {rvson}{A2}{rvsoff}+{BC}->{BE}={rvson}{A2}{rvsoff}  {rvson}{A2}{rvsoff}+{BC}->1={rvson}{A2}{rvsoff}"
2220 PRINT " {rvson}{A2}{rvsoff}+{BB}->{rvson}{A2}{rvsoff}={rvson}{A2}{rvsoff}  {rvson}{A2}{rvsoff}+{BB}->{rvson}{AC}{rvsoff}={rvson}{A2}{rvsoff}  {rvson}{A2}{rvsoff}+{BB}->{rvson}{AC}{rvsoff}={rvson}{A2}{rvsoff}  {rvson}{A2}{rvsoff}+{BB}->0={rvson}{A2}{rvsoff}"
2230 PRINT " {rvson}{A2}{rvsoff}+{AC}->{rvson}{A2}{rvsoff}={rvson}{A2}{rvsoff}  {rvson}{A2}{rvsoff}+{AC}->{rvson}{BB}{rvsoff}={rvson}{A2}{rvsoff}  {rvson}{A2}{rvsoff}+{AC}->{rvson}{BB}{rvsoff}={rvson}{A2}{rvsoff}  {rvson}{A2}{rvsoff}+{AC}->0={rvson}{A2}{rvsoff}"
2240 FOR  A = 23 TO 5 STEP - 1
2250 LET  Y = A * 40 + 55304
2260 POKE Y,0 : POKE Y + 10,0
2270 POKE Y + 20,0 : POKE Y + 30,0
2280 NEXT
2290 GOSUB  5500
3000 REM  ** 2/5 GFX SUBSYSTEM TEST **
3010 PRINT "{clr}{down} 2/5       GFX SUBSYSTEM TEST{down}"
3020 PRINT " CLR-TEST  SET-TEST  INV-TEST  GET-TEST"
3030 PRINT "----------------------------------------";
3040 PRINT " {BB}+{BE}->{BB}={BB}  {BB}+{BE}->{A1}={BB}  {BB}+{BE}->{A1}={BB}  {BB}+{BE}->0={BB}"
3050 PRINT " {BB}+{BC}->{BB}={BB}  {BB}+{BC}->{rvson}{BF}{rvsoff}={BB}  {BB}+{BC}->{rvson}{BF}{rvsoff}={BB}  {BB}+{BC}->0={BB}"
3060 PRINT " {BB}+{BB}-> ={BB}  {BB}+{BB}->{BB}={BB}  {BB}+{BB}-> ={BB}  {BB}+{BB}->1={BB}"
3070 PRINT " {BB}+{AC}->{BB}={BB}  {BB}+{AC}->{A2}={BB}  {BB}+{AC}->{A2}={BB}  {BB}+{AC}->0={BB}"
3080 PRINT
3090 PRINT " {A1}+{BE}->{BB}={A1}  {A1}+{BE}->{A1}={A1}  {A1}+{BE}->{BB}={A1}  {A1}+{BE}->1={A1}"
3100 PRINT " {A1}+{BC}->{A1}={A1}  {A1}+{BC}->{rvson}{AC}{rvsoff}={A1}  {A1}+{BC}->{rvson}{AC}{rvsoff}={A1}  {A1}+{BC}->0={A1}"
3110 PRINT " {A1}+{BB}->{BE}={A1}  {A1}+{BB}->{A1}={A1}  {A1}+{BB}->{BE}={A1}  {A1}+{BB}->1={A1}"
3120 PRINT " {A1}+{AC}->{A1}={A1}  {A1}+{AC}->{rvson}{BC}{rvsoff}={A1}  {A1}+{AC}->{rvson}{BC}{rvsoff}={A1}  {A1}+{AC}->0={A1}"
3130 PRINT
3140 PRINT " {rvson}{BF}{rvsoff}+{BE}->{rvson}{BF}{rvsoff}={rvson}{BF}{rvsoff}  {rvson}{BF}{rvsoff}+{BE}->{rvson}{AC}{rvsoff}={rvson}{BF}{rvsoff}  {rvson}{BF}{rvsoff}+{BE}->{rvson}{AC}{rvsoff}={rvson}{BF}{rvsoff}  {rvson}{BF}{rvsoff}+{BE}->0={rvson}{BF}{rvsoff}"
3150 PRINT " {rvson}{BF}{rvsoff}+{BC}->{BB}={rvson}{BF}{rvsoff}  {rvson}{BF}{rvsoff}+{BC}->{rvson}{BF}{rvsoff}={rvson}{BF}{rvsoff}  {rvson}{BF}{rvsoff}+{BC}->{BB}={rvson}{BF}{rvsoff}  {rvson}{BF}{rvsoff}+{BC}->1={rvson}{BF}{rvsoff}"
3160 PRINT " {rvson}{BF}{rvsoff}+{BB}->{BC}={rvson}{BF}{rvsoff}  {rvson}{BF}{rvsoff}+{BB}->{rvson}{BF}{rvsoff}={rvson}{BF}{rvsoff}  {rvson}{BF}{rvsoff}+{BB}->{BC}={rvson}{BF}{rvsoff}  {rvson}{BF}{rvsoff}+{BB}->1={rvson}{BF}{rvsoff}"
3170 PRINT " {rvson}{BF}{rvsoff}+{AC}->{rvson}{BF}{rvsoff}={rvson}{BF}{rvsoff}  {rvson}{BF}{rvsoff}+{AC}->{rvson}{BE}{rvsoff}={rvson}{BF}{rvsoff}  {rvson}{BF}{rvsoff}+{AC}->{rvson}{BE}{rvsoff}={rvson}{BF}{rvsoff}  {rvson}{BF}{rvsoff}+{AC}->0={rvson}{BF}{rvsoff}"
3180 PRINT
3190 PRINT " {rvson}{AC}{rvsoff}+{BE}->{rvson}{BF}{rvsoff}={rvson}{AC}{rvsoff}  {rvson}{AC}{rvsoff}+{BE}->{rvson}{AC}{rvsoff}={rvson}{AC}{rvsoff}  {rvson}{AC}{rvsoff}+{BE}->{rvson}{BF}{rvsoff}={rvson}{AC}{rvsoff}  {rvson}{AC}{rvsoff}+{BE}->1={rvson}{AC}{rvsoff}"
3200 PRINT " {rvson}{AC}{rvsoff}+{BC}->{A1}={rvson}{AC}{rvsoff}  {rvson}{AC}{rvsoff}+{BC}->{rvson}{AC}{rvsoff}={rvson}{AC}{rvsoff}  {rvson}{AC}{rvsoff}+{BC}->{A1}={rvson}{AC}{rvsoff}  {rvson}{AC}{rvsoff}+{BC}->1={rvson}{AC}{rvsoff}"
3210 PRINT " {rvson}{AC}{rvsoff}+{BB}->{rvson}{A2}{rvsoff}={rvson}{AC}{rvsoff}  {rvson}{AC}{rvsoff}+{BB}->{rvson}{AC}{rvsoff}={rvson}{AC}{rvsoff}  {rvson}{AC}{rvsoff}+{BB}->{rvson}{A2}{rvsoff}={rvson}{AC}{rvsoff}  {rvson}{AC}{rvsoff}+{BB}->1={rvson}{AC}{rvsoff}"
3220 PRINT " {rvson}{AC}{rvsoff}+{AC}->{rvson}{AC}{rvsoff}={rvson}{AC}{rvsoff}  {rvson}{AC}{rvsoff}+{AC}->{rvson} {rvsoff}={rvson}{AC}{rvsoff}  {rvson}{AC}{rvsoff}+{AC}->{rvson} {rvsoff}={rvson}{AC}{rvsoff}  {rvson}{AC}{rvsoff}+{AC}->0={rvson}{AC}{rvsoff}"
3230 FOR  A = 23 TO 5 STEP - 1
3240 LET  Y = A * 40 + 55304
3250 POKE Y,0 : POKE Y + 10,0
3260 POKE Y + 20,0 : POKE Y + 30,0
3270 NEXT
3280 GOSUB  5500
4000 REM  ** 3/5 GFX SUBSYSTEM TEST **
4010 PRINT "{clr}{down} 3/5       GFX SUBSYSTEM TEST{down}"
4020 PRINT " CLR-TEST  SET-TEST  INV-TEST  GET-TEST"
4030 PRINT "----------------------------------------";
4040 PRINT " {AC}+{BE}->{AC}={AC}  {AC}+{BE}->{BF}={AC}  {AC}+{BE}->{BF}={AC}  {AC}+{BE}->0={AC}"
4050 PRINT " {AC}+{BC}->{AC}={AC}  {AC}+{BC}->{rvson}{A1}{rvsoff}={AC}  {AC}+{BC}->{rvson}{A1}{rvsoff}={AC}  {AC}+{BC}->0={AC}"
4060 PRINT " {AC}+{BB}->{AC}={AC}  {AC}+{BB}->{A2}={AC}  {AC}+{BB}->{A2}={AC}  {AC}+{BB}->0={AC}"
4070 PRINT " {AC}+{AC}-> ={AC}  {AC}+{AC}->{AC}={AC}  {AC}+{AC}-> ={AC}  {AC}+{AC}->1={AC}"
4080 PRINT
4090 PRINT " {BF}+{BE}->{AC}={BF}  {BF}+{BE}->{BF}={BF}  {BF}+{BE}->{AC}={BF}  {BF}+{BE}->1={BF}"
4100 PRINT " {BF}+{BC}->{BF}={BF}  {BF}+{BC}->{rvson}{BB}{rvsoff}={BF}  {BF}+{BC}->{rvson}{BB}{rvsoff}={BF}  {BF}+{BC}->0={BF}"
4110 PRINT " {BF}+{BB}->{BF}={BF}  {BF}+{BB}->{rvson}{BC}{rvsoff}={BF}  {BF}+{BB}->{rvson}{BC}{rvsoff}={BF}  {BF}+{BB}->0={BF}"
4120 PRINT " {BF}+{AC}->{BE}={BF}  {BF}+{AC}->{BF}={BF}  {BF}+{AC}->{BE}={BF}  {BF}+{AC}->1={BF}"
4130 PRINT
4140 PRINT " {rvson}{A1}{rvsoff}+{BE}->{rvson}{A1}{rvsoff}={rvson}{A1}{rvsoff}  {rvson}{A1}{rvsoff}+{BE}->{rvson}{BB}{rvsoff}={rvson}{A1}{rvsoff}  {rvson}{A1}{rvsoff}+{BE}->{rvson}{BB}{rvsoff}={rvson}{A1}{rvsoff}  {rvson}{A1}{rvsoff}+{BE}->0={rvson}{A1}{rvsoff}"
4150 PRINT " {rvson}{A1}{rvsoff}+{BC}->{AC}={rvson}{A1}{rvsoff}  {rvson}{A1}{rvsoff}+{BC}->{rvson}{A1}{rvsoff}={rvson}{A1}{rvsoff}  {rvson}{A1}{rvsoff}+{BC}->{AC}={rvson}{A1}{rvsoff}  {rvson}{A1}{rvsoff}+{BC}->1={rvson}{A1}{rvsoff}"
4160 PRINT " {rvson}{A1}{rvsoff}+{BB}->{rvson}{A1}{rvsoff}={rvson}{A1}{rvsoff}  {rvson}{A1}{rvsoff}+{BB}->{rvson}{BE}{rvsoff}={rvson}{A1}{rvsoff}  {rvson}{A1}{rvsoff}+{BB}->{rvson}{BE}{rvsoff}={rvson}{A1}{rvsoff}  {rvson}{A1}{rvsoff}+{BB}->0={rvson}{A1}{rvsoff}"
4170 PRINT " {rvson}{A1}{rvsoff}+{AC}->{BC}={rvson}{A1}{rvsoff}  {rvson}{A1}{rvsoff}+{AC}->{rvson}{A1}{rvsoff}={rvson}{A1}{rvsoff}  {rvson}{A1}{rvsoff}+{AC}->{BC}={rvson}{A1}{rvsoff}  {rvson}{A1}{rvsoff}+{AC}->1={rvson}{A1}{rvsoff}"
4180 PRINT
4190 PRINT " {rvson}{BB}{rvsoff}+{BE}->{rvson}{A1}{rvsoff}={rvson}{BB}{rvsoff}  {rvson}{BB}{rvsoff}+{BE}->{rvson}{BB}{rvsoff}={rvson}{BB}{rvsoff}  {rvson}{BB}{rvsoff}+{BE}->{rvson}{A1}{rvsoff}={rvson}{BB}{rvsoff}  {rvson}{BB}{rvsoff}+{BE}->1={rvson}{BB}{rvsoff}"
4200 PRINT " {rvson}{BB}{rvsoff}+{BC}->{BF}={rvson}{BB}{rvsoff}  {rvson}{BB}{rvsoff}+{BC}->{rvson}{BB}{rvsoff}={rvson}{BB}{rvsoff}  {rvson}{BB}{rvsoff}+{BC}->{BF}={rvson}{BB}{rvsoff}  {rvson}{BB}{rvsoff}+{BC}->1={rvson}{BB}{rvsoff}"
4210 PRINT " {rvson}{BB}{rvsoff}+{BB}->{rvson}{BB}{rvsoff}={rvson}{BB}{rvsoff}  {rvson}{BB}{rvsoff}+{BB}->{rvson} {rvsoff}={rvson}{BB}{rvsoff}  {rvson}{BB}{rvsoff}+{BB}->{rvson} {rvsoff}={rvson}{BB}{rvsoff}  {rvson}{BB}{rvsoff}+{BB}->0={rvson}{BB}{rvsoff}"
4220 PRINT " {rvson}{BB}{rvsoff}+{AC}->{rvson}{A2}{rvsoff}h{rvson}{BB}{rvsoff}  {rvson}{BB}{rvsoff}+{AC}->{rvson}{BB}{rvsoff}={rvson}{BB}{rvsoff}  {rvson}{BB}{rvsoff}+{AC}->{rvson}{A2}{rvsoff}={rvson}{BB}{rvsoff}  {rvson}{BB}{rvsoff}+{AC}->1={rvson}{BB}{rvsoff}"
4230 FOR  A = 23 TO 5 STEP - 1
4240 LET  Y = A * 40 + 55304
4250 POKE Y,0 : POKE Y + 10,0
4260 POKE Y + 20,0 : POKE Y + 30,0
4270 NEXT
4280 GOSUB  5500
5000 REM  ** 4/5 GFX SUBSYSTEM TEST **
5010 PRINT "{clr}{down} 4/5       GFX SUBSYSTEM TEST{down}"
5020 PRINT " CLR-TEST  SET-TEST  INV-TEST  GET-TEST"
5030 PRINT "----------------------------------------";
5040 PRINT " {A2}+{BE}->{A2}={A2}  {A2}+{BE}->{rvson}{BC}{rvsoff}={A2}  {A2}+{BE}->{rvson}{BC}{rvsoff}={A2}  {A2}+{BE}->0={A2}"
5050 PRINT " {A2}+{BC}->{A2}={A2}  {A2}+{BC}->{rvson}{BE}{rvsoff}={A2}  {A2}+{BC}->{rvson}{BE}{rvsoff}={A2}  {A2}+{BC}->0={A2}"
5060 PRINT " {A2}+{BB}->{AC}={A2}  {A2}+{BB}->{A2}={A2}  {A2}+{BB}->{AC}={A2}  {A2}+{BB}->1={A2}"
5070 PRINT " {A2}+{AC}->{BB}={A2}  {A2}+{AC}->{A2}={A2}  {A2}+{AC}->{BB}={A2}  {A2}+{AC}->1={A2}"
5080 PRINT
5090 PRINT " {rvson}{BC}{rvsoff}+{BE}->{A2}={rvson}{BC}{rvsoff}  {rvson}{BC}{rvsoff}+{BE}->{rvson}{BC}{rvsoff}={rvson}{BC}{rvsoff}  {rvson}{BC}{rvsoff}+{BE}->{A2}={rvson}{BC}{rvsoff}  {rvson}{BC}{rvsoff}+{BE}->1={rvson}{BC}{rvsoff}"
5100 PRINT " {rvson}{BC}{rvsoff}+{BC}->{rvson}{BC}{rvsoff}={rvson}{BC}{rvsoff}  {rvson}{BC}{rvsoff}+{BC}->{rvson} {rvsoff}={rvson}{BC}{rvsoff}  {rvson}{BC}{rvsoff}+{BC}->{rvson} {rvsoff}={rvson}{BC}{rvsoff}  {rvson}{BC}{rvsoff}+{BC}->0={rvson}{BC}{rvsoff}"
5110 PRINT " {rvson}{BC}{rvsoff}+{BB}->{BF}={rvson}{BC}{rvsoff}  {rvson}{BC}{rvsoff}+{BB}->{rvson}{BC}{rvsoff}={rvson}{BC}{rvsoff}  {rvson}{BC}{rvsoff}+{BB}->{BF}={rvson}{BC}{rvsoff}  {rvson}{BC}{rvsoff}+{BB}->1={rvson}{BC}{rvsoff}"
5120 PRINT " {rvson}{BC}{rvsoff}+{AC}->{A1}={rvson}{BC}{rvsoff}  {rvson}{BC}{rvsoff}+{AC}->{rvson}{BC}{rvsoff}={rvson}{BC}{rvsoff}  {rvson}{BC}{rvsoff}+{AC}->{A1}={rvson}{BC}{rvsoff}  {rvson}{BC}{rvsoff}+{AC}->1={rvson}{BC}{rvsoff}"
5130 PRINT
5140 PRINT " {rvson}{BE}{rvsoff}+{BE}->{rvson}{BE}{rvsoff}={rvson}{BE}{rvsoff}  {rvson}{BE}{rvsoff}+{BE}->{rvson} {rvsoff}={rvson}{BE}{rvsoff}  {rvson}{BE}{rvsoff}+{BE}->{rvson} {rvsoff}={rvson}{BE}{rvsoff}  {rvson}{BE}{rvsoff}+{BE}->0={rvson}{BE}{rvsoff}"
5150 PRINT " {rvson}{BE}{rvsoff}+{BC}->{A2}={rvson}{BE}{rvsoff}  {rvson}{BE}{rvsoff}+{BC}->{rvson}{BE}{rvsoff}={rvson}{BE}{rvsoff}  {rvson}{BE}{rvsoff}+{BC}->{A2}={rvson}{BE}{rvsoff}  {rvson}{BE}{rvsoff}+{BC}->1={rvson}{BE}{rvsoff}"
5160 PRINT " {rvson}{BE}{rvsoff}+{BB}->{rvson}{A1}{rvsoff}={rvson}{BE}{rvsoff}  {rvson}{BE}{rvsoff}+{BB}->{rvson}{BE}{rvsoff}={rvson}{BE}{rvsoff}  {rvson}{BE}{rvsoff}+{BB}->{rvson}{A1}{rvsoff}={rvson}{BE}{rvsoff}  {rvson}{BE}{rvsoff}+{BB}->1={rvson}{BE}{rvsoff}"
5170 PRINT " {rvson}{BE}{rvsoff}+{AC}->{rvson}{BF}{rvsoff}={rvson}{BE}{rvsoff}  {rvson}{BE}{rvsoff}+{AC}->{rvson}{BE}{rvsoff}={rvson}{BE}{rvsoff}  {rvson}{BE}{rvsoff}+{AC}->{rvson}{BF}{rvsoff}={rvson}{BE}{rvsoff}  {rvson}{BE}{rvsoff}+{AC}->1={rvson}{BE}{rvsoff}"
5180 PRINT
5190 PRINT " {rvson} {rvsoff}+{BE}->{rvson}{BE}{rvsoff}={rvson} {rvsoff}  {rvson} {rvsoff}+{BE}->{rvson} {rvsoff}={rvson} {rvsoff}  {rvson} {rvsoff}+{BE}->{rvson}{BE}{rvsoff}={rvson} {rvsoff}  {rvson} {rvsoff}+{BE}->1={rvson} {rvsoff}"
5200 PRINT " {rvson} {rvsoff}+{BC}->{rvson}{BC}{rvsoff}={rvson} {rvsoff}  {rvson} {rvsoff}+{BC}->{rvson} {rvsoff}={rvson} {rvsoff}  {rvson} {rvsoff}+{BC}->{rvson}{BC}{rvsoff}={rvson} {rvsoff}  {rvson} {rvsoff}+{BC}->1={rvson} {rvsoff}"
5210 PRINT " {rvson} {rvsoff}+{BB}->{rvson}{BB}{rvsoff}={rvson} {rvsoff}  {rvson} {rvsoff}+{BB}->{rvson} {rvsoff}={rvson} {rvsoff}  {rvson} {rvsoff}+{BB}->{rvson}{BB}{rvsoff}={rvson} {rvsoff}  {rvson} {rvsoff}+{BB}->1={rvson} {rvsoff}"
5220 PRINT " {rvson} {rvsoff}+{AC}->{rvson}{AC}{rvsoff}={rvson} {rvsoff}  {rvson} {rvsoff}+{AC}->{rvson} {rvsoff}={rvson} {rvsoff}  {rvson} {rvsoff}+{AC}->{rvson}{AC}{rvsoff}={rvson} {rvsoff}  {rvson} {rvsoff}+{AC}->1={rvson} {rvsoff}"
5230 FOR  A = 23 TO 5 STEP - 1
5240 LET  Y = A * 40 + 55304
5250 POKE Y,0 : POKE Y + 10,0
5260 POKE Y + 20,0 : POKE Y + 30,0
5270 NEXT
5280 GOSUB  5500
5290 REM  CHECK-PASSED
5300 GOTO  6000
5500 LET  R = 55504 : LET  PX = 16 : LET  PY = 10
5510 FOR  A = 0 TO 3 : FOR  B = 0 TO 3
5520 POKE  R,6 : LET  PM = 0 : GOSUB  9990
5530 POKE  R,2 : REM  -CLR-
5540 IF   PEEK(R - 54272) = PEEK(R - 54274)  THEN   POKE  R,3 : GOTO  5560
5550 GOSUB  5790
5560 LET  R = R + 10 : LET  PX = PX + 20
5570 POKE  R,6 : LET  PM = 1 : GOSUB  9990
5580 POKE  R,2 : REM  -SET-
5590 IF   PEEK(R - 54272) = PEEK(R - 54274)  THEN   POKE  R,3 : GOTO  5610
5600 GOSUB  5790
5610 LET  R = R + 10 : LET  PX = PX + 20
5620 POKE  R,6 : LET  PM = 2 : GOSUB  9990
5630 POKE  R,2 : REM  -INV-
5640 IF   PEEK(R - 54272) = PEEK(R - 54274)  THEN   POKE  R,3 : GOTO  5660
5650 GOSUB  5790
5660 LET  R = R + 10 : LET  PX = PX + 20
5670 POKE  R,6 : LET  PM = 3 : GOSUB  9990
5680 POKE  R,2 : REM  -GET-
5690 IF   PEEK(R - 54274) = 48  AND  PM = 0  THEN   POKE  R,3 : POKE (R - 54272),48 : GOTO  5730
5700 IF   PEEK(R - 54274) = 49  AND  PM = 0  THEN   POKE  R,3 : POKE (R - 54272),48 : GOSUB  5790
5710 IF   PEEK(R - 54274) = 49  AND  PM = 1  THEN   POKE  R,3 : POKE (R - 54272),49 : GOTO  5730
5720 IF   PEEK(R - 54274) = 48  AND  PM = 1  THEN   POKE  R,3 : POKE (R - 54272),49 : GOSUB  5790
5730 LET  R = R + 10
5740 IF  B = 0  THEN   LET  PX = 17 : LET  PY = PY + 2
5750 IF  B = 1  THEN   LET  PX = 16 : LET  PY = PY + 3
5760 IF  B = 2  THEN   LET  PX = 17 : LET  PY = PY + 2
5770 IF  B = 3  THEN   LET  PX = 16 : LET  PY = PY + 3 : LET  R = R + 40
5780 NEXT : NEXT : RETURN
5790 REM  -ERROR DETECTED-
5800 IF  KA = 1  THEN   RETURN
5810 FOR  C = 0 TO 7 : POKE R - C,2 : NEXT
5820 GET A$ : IF A$ = "" THEN   GOTO  5820
5830 GET A$ : IF A$ < > "" THEN   GOTO  5830
5840 RETURN
6000 REM  ** 5/5 GFX SUBSYSTEM TEST **
6010 POKE 646,0 : PRINT "{clr}{down}{down}{down}{down}{down}{down}{down}{down}{down}{down}{down}{down}"; : LET R = 55296
6020 POKE 646,11 : PRINT "{right}{right}{right}{right}{right}{right}{right}{right}{right}{right}{right}5/5  CLIPPING TEST";
6030 LET PM = 1 : LET PX = 1 : LET PY = 0 : GOSUB 9990
6040 LET PM = 1 : LET PX = 0 : LET PY = 1 : GOSUB 9990
6050 LET PM = 1 : LET PX = 1 : LET PY = 1 : GOSUB 9990
6060 LET PM = 1 : LET PX = 78 : LET PY = 0 : GOSUB 9990
6070 LET PM = 1 : LET PX = 79 : LET PY = 1 : GOSUB 9990
6080 LET PM = 1 : LET PX = 78 : LET PY = 1 : GOSUB 9990
6090 LET PM = 1 : LET PX = 78 : LET PY = 49 : GOSUB 9990
6100 LET PM = 1 : LET PX = 79 : LET PY = 48 : GOSUB 9990
6110 LET PM = 1 : LET PX = 78 : LET PY = 48 : GOSUB 9990
6120 LET PM = 1 : LET PX = 1 : LET PY = 49 : GOSUB 9990
6130 LET PM = 1 : LET PX = 0 : LET PY = 48 : GOSUB 9990
6140 LET PM = 1 : LET PX = 1 : LET PY = 48 : GOSUB 9990
6150 POKE R,6 : LET PM = 3 : LET PX = 1 : LET PY = 1 : GOSUB 9990
6160 IF PM < > 1 THEN  6220
6170 LET PM = 3 : LET PX = 0 : LET PY = 0 : GOSUB 9990
6180 IF PM < > 0 THEN  6220
6190 LET PM = 3 : LET PX = - 1 : LET PY = - 1 : GOSUB 9990
6200 IF PM < > 3 THEN  6220
6210 POKE R,3 : GOTO 6250
6220 POKE R,2 : IF KA = 1 THEN 6250
6230 GET A$ : IF A$ = "" THEN 6230
6240 GET A$ : IF A$ < > "" THEN 6240
6250 POKE R + 39,6 : LET PM = 3 : LET PX = 78 : LET PY = 1 : GOSUB 9990
6260 IF PM < > 1 THEN  6320
6270 LET PM = 3 : LET PX = 79 : LET PY = 0 : GOSUB 9990
6280 IF PM < > 0 THEN  6320
6290 LET PM = 3 : LET PX = 80 : LET PY = - 1 : GOSUB 9990
6300 IF PM < > 3 THEN  6320
6310 POKE R + 39,3 : GOTO 6350
6320 POKE R + 39,2 : IF KA = 1 THEN 6350
6330 GET A$ : IF A$ = "" THEN 6330
6340 GET A$ : IF A$ < > "" THEN 6340
6350 POKE R + 999,6 : LET PM = 3 : LET PX = 78 : LET PY = 49 : GOSUB 9990
6360 IF PM < > 1 THEN  6420
6370 LET PM = 3 : LET PX = 79 : LET PY = 0 : GOSUB 9990
6380 IF PM < > 0 THEN  6420
6390 LET PM = 3 : LET PX = 80 : LET PY = - 1 : GOSUB 9990
6400 IF PM < > 3 THEN  6420
6410 POKE R + 999,3 : GOTO 6450
6420 POKE R + 999,2 : IF KA = 1 THEN 6450
6430 GET A$ : IF A$ = "" THEN 6430
6440 GET A$ : IF A$ < > "" THEN 6440
6450 POKE R + 960,6 : LET PM = 3 : LET PX = 1 : LET PY = 49 : GOSUB 9990
6460 IF PM < > 1 THEN  6520
6470 LET PM = 3 : LET PX = 79 : LET PY = 0 : GOSUB 9990
6480 IF PM < > 0 THEN  6520
6490 LET PM = 3 : LET PX = 80 : LET PY = - 1 : GOSUB 9990
6500 IF PM < > 3 THEN  6520
6510 POKE R + 960,3 : GOTO 6550
6520 POKE R + 960,2 : IF KA = 1 THEN 6550
6530 GET A$ : IF A$ = "" THEN 6530
6540 GET A$ : IF A$ < > "" THEN 6540
6550 REM  ** CLIPPING DONE **
6600 REM  ** BEAUTIFUL SOUTH **
6610 C = 6 : FOR A = 440 TO 999 : POKE 55296 + A,C : POKE 1024 + A,160 : NEXT
6620 C = 14 : FOR A = 439 TO 0 STEP - 1 : POKE 55296 + A,C : POKE 1024 + A,160 : NEXT
6630 POKE 53281,0 : POKE 646,1 : GOTO 6800
6640 REM  ** PAINT SHIP **
6641 DATA  1648435143,1652425542
6642 DATA  1656435943,1660426342
6643 DATA  1664436743,1668427042
6644 DATA  1670427537,1675374237
6645 DATA  1642374843,0222193619
6646 DATA  0223203520,0224212521
6647 DATA  0228212921,0232213321
6648 DATA  1659375912,1648375914
6649 DATA  1758155815,1670375914
6650 DATA  1760156015,0129093009
6651 DATA  0128103010,0128113111
6652 DATA  0127123112,0127133213
6653 DATA  0126143214,0126153315
6654 DATA  0125163316,0125173417
6655 DATA  0124183418,1660126512
6656 DATA  1660156713,0830063206
6657 DATA  0830073007
6660 REM  ** PAINT SUN **
6661 DATA  1600080208,1603070507
6662 DATA  1606060606,1607050703
6663 DATA  1608020800,0700000300
6664 DATA  0700010301,0700020302
6665 DATA  0700030203
6670 REM  ** PAINT CLOUD **
6671 DATA  1648054502,1645024104
6672 DATA  1641044106,1642075107
6673 DATA  1652065206,1652055003
6674 DATA  1649034803,0122012201
6675 DATA  0121022502,0121032503
6680 REM  ** PAINT BIRDS **
6681 DATA  1662036203,1663026502
6682 DATA  1666036603,1667046704
6683 DATA  1668036803,1669027102
6684 DATA  1672037203,1674027402
6685 DATA  1675017501,1676027602
6686 DATA  1677017701,1678027802
6690 REM  ** PAINT ISLAND **
6691 DATA  1606340633,1606321028
6692 DATA  1611281128,1612271826
6693 DATA  1621262326,1637283728
6694 DATA  1638293829,1639303835
6695 DATA  1838353237,1632372638
6696 DATA  1625391639,1615381438
6697 DATA  0708131613,0705141814
6698 DATA  0704151915,0703161916
6699 DATA  0703171817,0705181618
6700 DATA  0708191219
6710 REM  ** PAINT JETTY **
6711 DATA  1600400931,1600400743
6712 DATA  1607431634,1600410043
6713 DATA  1601410143,1606440646
6714 DATA  1607440746,1611391141
6715 DATA  1612391241,0904160616
6716 DATA  0903170717,0902180618
6717 DATA  0901190519,0901200420
6718 DATA  0903210321
6720 REM  ** PAINT HOUSE **
6721 DATA  1623292320,1636293620
6722 DATA  1626222625,1626223022
6723 DATA  1631223125,1626253125
6724 DATA  1621193819,0812101710
6725 DATA  0812111211,0816111711
6726 DATA  0812121212,0816121712
6727 DATA  0812131713,0812141714
6728 DATA  1621192911,1630113819
6729 DATA  0914061506,0913071607
6730 DATA  0912081708,0911091809
6740 REM  ** PAINT TREE **
6741 DATA  1619291924,1621292124
6742 DATA  1618231820,1620232020
6743 DATA  1617191716,1619191916
6744 DATA  0910141014,0910131013
6745 DATA  0910121012,0909110911
6746 DATA  0909100910,0909090909
6747 DATA  0909080908,1616161117
6748 DATA  1611171312,1613120713
6749 DATA  1607120711,1608101410
6750 DATA  1615091507,1616061605
6751 DATA  1617051805,1618061809
6752 DATA  1619092209,1623102311
6753 DATA  1622122213,1621132113
6754 DATA  1620142014,1621152115
6755 DATA  1622162216,1622172217
6756 DATA  1621182018,1618151815
6757 DATA  1815151516,1820172018
6758 DATA  1621142114,1308030803
6759 DATA  1308040804,1304051105
6760 DATA  1304060406,1306061006
6761 DATA  1306071007,1306080608
6762 DATA  1310081008,0507070707
6763 DATA  0510061006,0504060406
6764 DATA  -1
6800 READ  A : IF  A = - 1  THEN   FOR A = 0 TO 2500 : NEXT : GOTO  7000
6810 M = INT (A / 100000000) : A = A - (M * 100000000) : X1 = INT (A / 1000000) : A = A - (X1 * 1000000)
6820 Y1 = INT (A / 10000) : A = A - (Y1 * 10000) : X2 = INT (A / 100) : A = A - (X2 * 100) : Y2 = A
6830 IF M = 16 THEN PM = 0 : GOSUB 6900 : GOTO 6800
6840 IF M = 17 THEN PM = 1 : GOSUB 6900 : GOTO 6800
6850 IF M = 18 THEN PM = 2 : GOSUB 6900 : GOTO 6800
6860 FOR A = X1 TO X2 : POKE 55296 + (Y1 * 40) + A,M : NEXT : GOTO 6800
6900 DX = ABS (X2 - X1) : SX = - 1 : IF X1 < X2 THEN SX = 1
6910 DY = ABS (Y2 - Y1) : SY = - 1 : IF Y1 < Y2 THEN SY = 1
6920 ER = - DY : IF DX > DY THEN ER = DX
6930 ER = INT (ER / 2)
6940 PX = X1 : PY = Y1 : GOSUB 9990
6950 IF X1 = X2 AND Y1 = Y2 THEN RETURN
6960 E2 = ER
6970 IF E2 > - DX THEN ER = ER - DY : X1 = X1 + SX
6980 IF E2 < DY THEN ER = ER + DX : Y1 = Y1 + SY
6990 GOTO 6940
7000 REM  ** PAINT GAMEBOY **
7010 R = 55296 : D = 1024 : POKE 53281,0 : POKE 646,7
7020 FOR A = 9 TO 0 STEP - 1 : FOR B = 990 TO 0 STEP - 10 : POKE D + B + A,160 : POKE R + B + A,12 : NEXT B : NEXT A
7030 POKE 53281,12 : PRINT "{clr}"; : FOR Y = 0 TO 17
7040 FOR X = 00 TO 01 : POKE R + X + Y * 40,01 : NEXT
7050 FOR X = 02 TO 07 : POKE R + X + Y * 40,15 : NEXT
7060 FOR X = 08 TO 31 : POKE R + X + Y * 40,12 : NEXT
7070 FOR X = 32 TO 37 : POKE R + X + Y * 40,15 : NEXT
7080 FOR X = 38 TO 39 : POKE R + X + Y * 40,01 : NEXT
7090 NEXT
7100 FOR Y = 18 TO 19
7110 FOR X = 00 TO 01 : POKE R + X + Y * 40,01 : NEXT
7120 FOR X = 02 TO 37 : POKE R + X + Y * 40,15 : NEXT
7130 FOR X = 38 TO 39 : POKE R + X + Y * 40,01 : NEXT
7140 NEXT
7150 FOR Y = 20 TO 24
7160 FOR X = 00 TO 39 : POKE R + X + Y * 40,01 : NEXT
7170 NEXT
7180 POKE R + 677,1 : POKE R + 717,1 : POKE R + 756,1 : POKE R + 757,1 : POKE R + 762,1 : POKE R + 794,1
7190 POKE R + 795,1 : POKE R + 796,1 : POKE R + 797,1 : POKE R + 799,2 : POKE R + 838,2 : POKE R + 839,2
7200 POKE R + 878,2 : POKE R + 879,2 : POKE R + 919,2 : POKE R + 954,2 : POKE R + 955,2 : POKE R + 993,2
7210 POKE R + 994,2 : POKE R + 995,2 : POKE R + 996,2 : POKE R + 844,0 : POKE R + 845,0 : POKE R + 884,0
7220 POKE R + 885,0 : POKE R + 922,0 : POKE R + 923,0 : POKE R + 924,0 : POKE R + 925,0 : POKE R + 926,0
7230 POKE R + 927,0 : POKE R + 962,0 : POKE R + 963,0 : POKE R + 964,0 : POKE R + 965,0 : POKE R + 966,0
7240 POKE R + 967,0
7250 LET  PX = 0 : LET  PY = 0 : LET  PM = 1
7260 FOR  PX = 78 TO 0 STEP - 2
7270 FOR  A = 24 TO 0 STEP - 1
7280 LET  PY = A * 2
7290 IF  PY < 38  THEN   GOTO  7330
7300 GOSUB  9990
7310 NEXT A : NEXT PX
7320 LET  PM = 2 : GOTO  7350
7330 IF  PX < 14  OR  PX > 64  THEN   GOTO  7300
7340 LET A = 0 : GOTO  7310
7350 FOR  PX = 1 TO 79 STEP + 2
7360 FOR  A = 0 TO 24
7370 LET  PY = A * 2
7380 IF  PY < 38  THEN   GOTO 7420
7390 GOSUB  9990
7400 NEXT A : NEXT PX
7410 LET  PM = 1 : GOTO  7440
7420 IF  PX < 15  OR  PX > 65  THEN   GOTO  7390
7430 LET A = 18 : GOTO  7400
7440 FOR A = 24 TO 0 STEP - 1
7450 LET PY = A * 2 + 1
7460 FOR PX = 79 TO 0 STEP - 2
7470 IF  PY < 38  THEN   GOSUB  7510
7480 GOSUB  9990
7490 NEXT PX : NEXT A
7500 LET  PM = 2 : GOTO  7530
7510 IF  PX < 66  AND  PX > 14  THEN   LET  PX = 13
7520 RETURN
7530 FOR A = 0 TO 24
7540 LET PY = A * 2 + 1
7550 FOR PX = 0 TO 79 STEP + 2
7560 IF  PY < 38  THEN   GOSUB  7600
7570 GOSUB  9990
7580 NEXT PX : NEXT A
7590 GOTO  7620
7600 IF  PX > 13  AND  PX < 65  THEN   LET  PX = 66
7610 RETURN
7620 LET  PM = 1 : LET  X = 14
7630 LET  PY = 37 : FOR PX = 14 TO 65 : GOSUB  9990 : NEXT
7640 LET  PY = 36 : LET  PX = 15 : GOSUB  9990 : LET  PX = 64 : GOSUB  9990
7650 FOR PY = 36 TO 0 STEP - 1 : LET  PX = X : GOSUB  9990 : LET  PX = PX + 51 : GOSUB  9990 : NEXT
7660 POKE 53281,9
8000 REM  ** WRITE NINTENDO **
8010 FOR PY = 24 TO 31 : FOR PX = 16 TO 63 : READ PM : GOSUB 9990 : NEXT : NEXT
8020 REM
8030 DATA  1,1,0,0,0,1,1,0,1,1,0,0
8040 DATA  0,0,0,0,0,0,0,0,0,0,0,0
8050 DATA  0,0,0,0,0,0,0,0,0,0,0,0
8060 DATA  0,0,0,1,1,0,0,0,0,0,0,0
8070 REM
8080 DATA  1,1,1,0,0,1,1,0,1,1,0,0
8090 DATA  0,0,0,0,0,0,1,1,0,0,0,0
8100 DATA  0,0,0,0,0,0,0,0,0,0,0,0
8110 DATA  0,0,0,1,1,0,0,0,0,0,0,0
8120 REM
8130 DATA  1,1,1,0,0,1,1,0,0,0,0,0
8140 DATA  0,0,0,0,0,1,1,1,1,0,0,0
8150 DATA  0,0,0,0,0,0,0,0,0,0,0,0
8160 DATA  0,0,0,1,1,0,0,0,0,0,0,0
8170 REM
8180 DATA  1,1,0,1,0,1,1,0,1,1,0,1
8190 DATA  1,0,1,1,0,0,1,1,0,0,1,1
8200 DATA  1,1,0,0,1,1,0,1,1,0,0,0
8210 DATA  1,1,1,1,1,0,0,1,1,1,1,0
8220 REM
8230 DATA  1,1,0,1,0,1,1,0,1,1,0,1
8240 DATA  1,1,0,1,1,0,1,1,0,1,1,0
8250 DATA  0,1,1,0,1,1,1,0,1,1,0,1
8260 DATA  1,0,0,1,1,0,1,1,0,0,1,1
8270 REM
8280 DATA  1,1,0,0,1,1,1,0,1,1,0,1
8290 DATA  1,0,0,1,1,0,1,1,0,1,1,1
8300 DATA  1,1,1,0,1,1,0,0,1,1,0,1
8310 DATA  1,0,0,1,1,0,1,1,0,0,1,1
8320 REM
8330 DATA  1,1,0,0,1,1,1,0,1,1,0,1
8340 DATA  1,0,0,1,1,0,1,1,0,1,1,0
8350 DATA  0,0,0,0,1,1,0,0,1,1,0,1
8360 DATA  1,0,0,1,1,0,1,1,0,0,1,1
8370 REM
8380 DATA  1,1,0,0,0,1,1,0,1,1,0,1
8390 DATA  1,0,0,1,1,0,1,1,0,0,1,1
8400 DATA  1,1,1,0,1,1,0,0,1,1,0,0
8410 DATA  1,1,1,1,1,0,0,1,1,1,1,0
8420 REM
8430 REM  ** WRITE TETRIS **
8440 FOR PX = 16 TO 63 : FOR PY = 12 TO 1 STEP - 1 : READ PM : GOSUB 9990 : NEXT : NEXT
8450 REM
8460 DATA  0,0,0,0,0,0,0,0,1,1,1,1
8470 DATA  0,0,0,0,0,0,0,0,0,1,0,1
8480 DATA  0,0,0,0,0,0,0,0,0,0,1,1
8490 DATA  1,1,1,1,1,1,1,1,1,1,1,1
8500 DATA  1,1,1,1,1,1,0,0,0,0,0,1
8510 DATA  1,1,1,1,1,1,1,1,1,1,1,1
8520 DATA  0,0,0,0,0,0,0,0,0,0,1,1
8530 DATA  0,0,0,0,0,0,0,0,0,1,0,1
8540 DATA  0,0,0,0,0,0,0,0,1,1,1,1
8550 DATA  0,0,0,0,0,0,0,0,0,0,0,0
8560 DATA  1,1,1,1,1,1,1,1,1,1,1,1
8570 DATA  1,1,1,1,1,1,0,0,0,0,0,1
8580 DATA  1,1,1,1,1,1,1,1,1,1,1,1
8590 DATA  0,0,0,0,0,0,0,0,0,0,0,0
8600 DATA  1,1,0,0,0,1,1,0,0,0,1,1
8610 DATA  1,1,1,0,1,1,1,1,0,1,0,1
8620 DATA  1,1,1,1,0,0,0,0,1,0,0,1
8630 DATA  1,1,1,1,1,0,0,1,1,1,1,1
8640 DATA  0,0,0,0,0,0,0,0,0,0,0,0
8650 DATA  0,0,0,0,0,0,0,0,1,1,1,1
8660 DATA  0,0,0,0,0,0,0,0,0,1,0,1
8670 DATA  0,0,0,0,0,0,0,0,0,0,1,1
8680 DATA  1,1,1,1,1,1,1,1,1,1,1,1
8690 DATA  1,1,1,1,1,1,0,0,0,0,0,1
8700 DATA  1,1,1,1,1,1,1,1,1,1,1,1
8710 DATA  0,0,0,0,0,0,0,0,0,0,1,1
8720 DATA  0,0,0,0,0,0,0,0,0,1,0,1
8730 DATA  0,0,0,0,0,0,0,0,1,1,1,1
8740 DATA  0,0,0,0,0,0,0,0,0,0,0,0
8750 DATA  1,1,1,1,1,1,1,1,1,1,1,1
8760 DATA  1,1,1,1,1,1,0,0,0,0,0,1
8770 DATA  1,1,1,1,1,1,1,1,1,1,1,1
8780 DATA  0,0,0,0,0,0,0,0,0,0,0,0
8790 DATA  1,1,1,1,1,0,1,1,1,1,1,1
8800 DATA  1,1,1,1,0,0,1,0,0,0,0,1
8810 DATA  1,1,1,0,0,0,0,1,1,1,1,0
8820 DATA  1,1,0,0,0,0,0,0,1,1,0,0
8830 DATA  0,0,0,0,0,0,0,0,0,0,0,0
8840 DATA  1,1,1,1,1,1,1,1,1,1,1,1
8850 DATA  1,1,1,1,1,1,0,0,0,0,0,1
8860 DATA  1,1,1,1,1,1,1,1,1,1,1,1
8870 DATA  0,0,0,0,0,0,0,0,0,0,0,0
8880 DATA  1,1,1,1,0,1,1,1,1,1,1,1
8890 DATA  1,1,1,0,1,1,0,0,0,1,1,0
8900 DATA  1,1,0,1,1,1,0,0,1,1,0,1
8910 DATA  1,0,1,1,1,1,0,1,1,0,1,1
8920 DATA  0,1,1,1,1,1,1,1,0,1,0,1
8930 DATA  1,1,1,1,1,1,1,0,1,1,1,1
8950 LET  PY = 17 : FOR PX = 26 TO 53 : GOSUB 9990 : NEXT
8955 LET  PY = 20 : FOR PX = 26 TO 53 : GOSUB 9990 : NEXT
8960 LET  PX = 25 : LET  PY = 18 : GOSUB 9990 : LET  PY = 19 : GOSUB 9990
8965 LET  PX = 54 : LET  PY = 18 : GOSUB 9990 : LET  PY = 19 : GOSUB 9990
8970 FOR B = 0 TO 10
8975 FOR A = 0 TO 100 : NEXT : PRINT "{down}{down}{down}{down}{down}{down}{down}{down}{down}{right}{right}{right}{right}{right}{right}{right}{right}{right}{right}{right}{right}{right}BREAKING NEWS!{home}";
8980 FOR A = 0 TO 100 : NEXT : PRINT "{down}{down}{down}{down}{down}{down}{down}{down}{down}{right}{right}{right}{right}{right}{right}{right}{right}{right}{right}{right}{right}{right}{rvson}BREAKING NEWS!{rvsoff}{home}";
8985 NEXT
9000 REM  ** TRUM-PET-SCII **
9010 R = 55296 : D = 1024
9020 FOR A = 0 TO 9 : FOR B = 0 TO 990 STEP 10 : POKE D + B + A,160 : POKE R + B + A,12 : NEXT B : NEXT A
9030 POKE 53281,0 : POKE 646,12 : PRINT "{home}";
9040 FOR A = 0 TO 116 : READ X : READ Y : POKE 55296 + X + (Y * 40),11 : NEXT
9050 FOR A = 117 TO 152 : READ X : READ Y : POKE 55296 + X + (Y * 40),1 : NEXT : GOTO 9100
9060 REM  ** DRAW SHADOW DATA **
9061 DATA  15,02,16,03,16,04,17,05,19,06
9062 DATA  20,06,20,05,20,04,21,06,22,06
9063 DATA  23,06,24,06,25,06,26,06,27,06
9064 DATA  28,06,29,06,31,06,32,06,33,06
9065 DATA  34,06,34,05,33,05,32,05,31,05
9066 DATA  30,05,29,05,28,05,27,05,28,04
9067 DATA  29,04,30,04,31,04,32,04,33,04
9068 DATA  34,04,35,04,35,03,33,03,32,03
9069 DATA  31,03,30,03,30,02,29,02,34,07
9070 DATA  35,07,32,07,31,07,30,07,29,07
9071 DATA  28,07,27,07,26,07,25,07,24,07
9072 DATA  23,07,22,07,21,07,20,07,26,08
9073 DATA  25,08,26,09,25,10,26,10,27,10
9074 DATA  26,11,26,12,25,13,26,13,24,14
9075 DATA  27,14,25,17,25,18,24,23,27,23
9076 DATA  28,23,29,23,30,23,28,22,29,22
9077 DATA  30,22,31,22,32,22,31,21,32,21
9078 DATA  33,21,34,20,35,19,35,18,36,18
9079 DATA  34,17,35,17,36,17,36,16,35,16
9080 DATA  34,16,34,15,35,15,36,15,34,14
9081 DATA  33,14,33,13,34,13,33,12,33,11
9082 DATA  32,10,33,10,31,09,32,09,32,08
9083 DATA  33,09,34,09,35,10,36,10,35,11
9084 DATA  35,12,37,12,03,13,04,13,05,13
9085 DATA  06,13,07,13,08,13,09,13,03,14
9086 DATA  04,14,05,14,06,14,07,14,08,14
9087 DATA  09,14,10,14,03,15,04,15,05,15
9088 DATA  06,15,07,15,08,15,09,15,10,15
9089 DATA  11,15,04,16,05,16,06,16,07,16
9090 DATA  08,16,09,16,10,16,10,17,25,16
9091 DATA  26,16,26,19,25,19
9100 REM  ** SHAPE IT **
9110 FOR  B = 0 TO 641
9120 READ  A : PX = INT (A / 100)
9130 PY = A - (PX * 100) : PM = 0 : GOSUB 9990
9140 NEXT
9150 FOR  A = 0 TO 14
9160 READ B : READ C : POKE B,C
9170 NEXT : GOTO 9800
9200 REM  ** SHAPE DATA **
9205 DATA  6113,6013,5913,5814,5714,5614
9210 DATA  5514,5415,5315,5215,5115,5015
9215 DATA  4915,4815,4714,4614,4514,4414
9220 DATA  4314,4214,4114,4014,3914,4013
9225 DATA  3913,3813,3713,3612,3512,3411
9230 DATA  3311,3210,3209,3108,3107,3006
9235 DATA  3005,3004,3003,3002,3104,3205
9240 DATA  3306,3406,3507,3607,3706,3806
9245 DATA  3906,4006,4106,4205,4305,4405
9250 DATA  4505,4604,4704,4803,4903,5002
9255 DATA  5102,5202,5301,5401,5501,5600
9260 DATA  5700,5800,5900,6000,6100,6200
9265 DATA  6301,6401,6501,6601,6702,6802
9270 DATA  6903,7004,7105,7206,7207,7108
9275 DATA  7009,6910,6810,6711,6611,6512
9280 DATA  6412,6312,6212,6112,6012,5912
9285 DATA  5812,5712,5612,5512,5412,5312
9290 DATA  5212,5112,5012,4912,4812,4712
9295 DATA  4612,4511,4411,4311,4210,4109
9300 DATA  5108,5209,5309,5409,5509,5609
9305 DATA  5710,5810,5910,6010,6111,6211
9310 DATA  6311,6510,6409,6408,6307,6206
9315 DATA  6106,6005,6504,6605,6706,6708
9320 DATA  6809,6612,6513,6613,6713,6714
9325 DATA  6814,6514,6515,6616,6617,6717
9330 DATA  6817,6917,7017,7118,7218,7318
9335 DATA  7418,7518,6618,6619,6719,6820
9340 DATA  6920,7020,7120,7220,7320,7420
9345 DATA  7520,7620,7720,7109,7209,7309
9350 DATA  7410,7411,7412,7413,7414,7415
9355 DATA  7416,7517,7617,7716,7816,7817
9360 DATA  7718,7619,7521,7421,7321,7422
9365 DATA  7322,7222,7122,7022,6921,6821
9370 DATA  6822,6823,6824,6825,6925,7024
9375 DATA  7023,7323,7423,7324,7325,7524
9380 DATA  7525,7526,7427,7428,7429,7330
9385 DATA  7331,7332,7433,7534,7634,7734
9390 DATA  7635,7535,7435,7335,7234,7336
9395 DATA  7337,7438,7539,7439,7339,7238
9400 DATA  7240,7241,7341,7242,7342,7143
9405 DATA  7243,7343,7443,7543,7044,7144
9410 DATA  7344,7644,7744,7844,6945,7045
9415 DATA  7145,7345,7445,6846,7246,7346
9420 DATA  7446,7546,7646,7746,7846,6847
9425 DATA  6947,7247,7347,7447,7547,7647
9430 DATA  7747,7847,6748,6848,6948,7248
9435 DATA  7348,7448,7548,7648,7748,7848
9440 DATA  7129,7228,7227,7226,7126,7026
9445 DATA  6926,6927,6928,6929,7030,7031
9450 DATA  7032,7033,7034,7135,7136,7137
9455 DATA  7138,7139,7040,6941,6842,6743
9460 DATA  6644,6545,6445,6345,6344,6443
9465 DATA  6442,6541,6640,6739,6738,6737
9470 DATA  6246,6147,6047,5947,5847,5747
9475 DATA  5746,5845,5844,5843,5648,5548
9480 DATA  5448,5348,5248,5148,5048,4948
9485 DATA  4848,4947,4847,4846,4845,4844
9490 DATA  4743,4544,4645,4746,4646,4546
9495 DATA  4446,4347,4247,4147,3848,3948
9500 DATA  4048,4148,4248,4348,4445,4344
9505 DATA  4243,4142,4141,4040,4039,4038
9510 DATA  4037,4036,4035,4034,4133,4132
9515 DATA  4131,4130,4129,4028,4027,4026
9520 DATA  3925,3825,3824,3924,4023,4123
9525 DATA  3823,3822,3821,3820,3720,3920
9530 DATA  4019,3819,3818,3817,4116,4017
9535 DATA  3917,3717,3616,3515,3615,3715
9540 DATA  3815,4315,4216,4217,4218,4219
9545 DATA  4220,4021,4121,4221,4222,4223
9550 DATA  4224,4225,4226,4227,4228,4328
9555 DATA  4329,6430,6429,6528,6527,6626
9560 DATA  6625,6421,6422,6322,6123,6023
9565 DATA  5924,5824,5723,5623,4823,4723
9570 DATA  4623,4522,4620,4720,4820,5720
9575 DATA  5820,5920,6020,6218,6117,6116
9580 DATA  6017,5916,5917,5817,5717,5618
9585 DATA  5519,5420,5320,5219,5118,5117
9590 DATA  4919,4819,4718,4618,4517,4417
9595 DATA  5121,5122,5023,5024,5025,4925
9600 DATA  4926,5026,5027,4927,4828,4829
9605 DATA  4730,4731,4732,4633,4634,5128
9610 DATA  5228,5327,5426,5425,5325,5427
9615 DATA  5527,5628,5629,5730,5731,5732
9620 DATA  5833,5834,5033,5032,5131,5231
9625 DATA  5332,5333,5334,5335,5336,5337
9630 DATA  5338,5238,5237,5236,5235,5234
9635 DATA  5134,5135,5136,5137,5138,5038
9640 DATA  5039,4940,5041,5142,5242,5341
9645 DATA  5440,5339,5240,5140,2835,2735
9650 DATA  2636,2536,2436,2435,2335,2235
9655 DATA  2234,2334,2333,2233,2232,2332
9660 DATA  2331,2431,2430,2330,2329,2328
9665 DATA  2229,2228,2227,2128,2127,2027
9670 DATA  2026,1927,1926,1826,1825,1726
9675 DATA  1725,1625,1624,1524,1525,1425
9680 DATA  1424,1324,1325,1225,1224,1124
9685 DATA  1125,1025,1024,0924,0925,0825
9690 DATA  0824,0724,0725,0726,0625,0626
9695 DATA  0627,0526,0527,0528,0428,0429
9700 DATA  0529,0530,0430,0531,0631,0532
9705 DATA  0632,0732,0633,0733,0833,0834
9710 DATA  0934,0933,1033,1034,1134,1135
9715 DATA  1235,1234,1334,1335,1435,1434
9720 DATA  1534,1535,1635,1634,1734,1735
9725 DATA  1835,1834,1934,1935,2035,2135
9730 DATA  2036,2136,2236,2336,2337,2437
9735 DATA  2537,2637,2736,2836,2935,3035
9750 REM  ** TRUMP SAYING **
9760 DATA  1548,147,1549,148,1550,143,1551,144
9770 DATA  1589,148,1590,136,1591,133
9780 DATA  1630,131,1631,143,1632,149,1633,142,1634,148
9790 DATA  1671,161,1672,161,1673,161
9800 REM  ** THE RESULT **
9801 LET  TE = TI : LET  HE = INT (TE / 60 / 60 / 60) : LET  ME = INT (TE / 60 / 60) - (HE * 60)
9802 IF KA = 1 THEN LET TK = TE
9803 LET  HK = INT (TK / 60 / 60 / 60) : LET  MK = INT (TK / 60 / 60) - (HK * 60)
9804 LET  TR = TE - TK : LET  HR = INT (TR / 60 / 60 / 60) : LET  MR = INT (TR / 60 / 60) - (HR * 60)
9811 LET  SE = INT (TE / 60) - ((HE * 60 * 60) + (ME * 60))
9812 LET  SK = INT (TK / 60) - ((HK * 60 * 60) + (MK * 60))
9813 LET  SR = INT (TR / 60) - ((HR * 60 * 60) + (MR * 60))
9821 LET  GE = INT ((TE - ((HE * 60 * 60 * 60) + (ME * 60 * 60) + (SE * 60))) / 6)
9822 LET  GK = INT ((TK - ((HK * 60 * 60 * 60) + (MK * 60 * 60) + (SK * 60))) / 6)
9823 LET  GR = INT ((TR - ((HR * 60 * 60 * 60) + (MR * 60 * 60) + (SR * 60))) / 6)
9831 LET  RE = ((HE * 100000) + (ME * 1000) + (SE * 10) + GE) * 10 : LET  RE = RE + 800000000
9832 LET  RR = ((HR * 100000) + (MR * 1000) + (SR * 10) + GR) * 10 : LET  RR = RR + 800000000
9870 LET C = PEEK(646) : PRINT "{home}"; : FOR A = 0 TO 9 : PRINT "{A6}{A6}{A6}{A6}{A6}{A6}{A6}{A6}{A6}{A6}{A6}{A6}" : NEXT : POKE 646,15
9880 PRINT "{home}{down}{down}{down}{down}{down}{down}{down}{down}{right}{right}{right}{right}{right}{right}";(GR * 10) + 100;
9890 PRINT "{left}{left}{left}{left}.{left}{left}{left}{left}{left}";SR + 100;
9900 PRINT "{left}{left}{left}{left}:{left}{left}{left}{left}{left}";MR + 100;
9910 IF  KA = 0  THEN  9920
9911 PRINT "{clr}";
9912 LET AK = INT (TK / 256)
9913 LET BK = TK - (AK * 256)
9914 POKE 1024,AK : POKE 1025,BK
9915 RESTORE : CLR
9916 LET  TK = ( PEEK(1024) * 256) + PEEK(1025)
9917 LET  KA = 2 : GOTO  1010
9920 POKE 1100,178 : POKE 646,C : PRINT "{home}{down}{down}{down}{down}{down}{down}{down}{down}{A6} {right}{right}{right}{right}{right}{right}{right}{right} {A6}"; : POKE 646,12
9930 PRINT "{home}{down}{right} LAUFZEIT "; : PRINT "{home}{down}{down}{right}AUSWERTUNG";
9940 PRINT "{home}{down}{down}{down}{right}----------"; : POKE 1103,176 : POKE 1102,178 : POKE 1101,176
9950 PRINT "{home}{down}{down}{down}{down}{right}{right}{right}{right}{right}{right}";(GE * 10) + 100;
9951 PRINT "{left}{left}{left}{left}.{left}{left}{left}{left}{left}";SE + 100;
9952 PRINT "{left}{left}{left}{left}:{left}{left}{left}{left}{left}";ME + 100;
9953 PRINT "{home}{down}{down}{down}{down}{A6} {right}{right}{right}{right}{right}{right}{right}{right} {A6}";
9955 PRINT "{home}{down}{down}{down}{down}{down}{right}{right}{right}{right}{right}{right}";(GK * 10) + 100;
9956 PRINT "{left}{left}{left}{left}.{left}{left}{left}{left}{left}";SK + 100;
9957 PRINT "{left}{left}{left}{left}:{left}{left}{left}{left}{left}";MK + 100;
9958 PRINT "{home}{down}{down}{down}{down}{down}{A6} -{right}{right}{right}{right}{right}{right}{right} {A6}";
9959 GIPS = INT (4572 / (TR / 60) * 1000) / 1000
9960 POKE 646,C : POKE 1063,133 : PRINT "{home}{down}{down}{down}{down}{down}{down}{down}{right} DEIN PRG {down}{down}{down}{down}{down}{down}{down}{down}{down}{down}{down}{down}{down}{down}"
9970 POKE 1062,148 : PRINT "MR.BIDEN GET" : POKE 1061,148
9980 PRINT "            " : POKE 1060,129 : PRINT "            {up}{up}{up}" : POKE 1059,146 : END
9990 IF  KA = 1  THEN   RETURN
9995 GOTO  11000
9999 REM  **TUTMARK (D)ONE BY RATTE/A1K**
```

</details>

<details>
<summary>Testcore1 &ndash; clear but slow / übersichtlich, aber langsam (net / netto 41 min 14.4 s)</summary>

The first version of the point routine: it decodes the character into four pixel variables, changes one, and encodes the code back with `IF` queries. / Die erste Version der Punktroutine: Sie entschlüsselt das Zeichen in vier Pixelvariablen, ändert eine davon und schreibt den Code mit `IF`-Abfragen zurück.

```basic
10000 rem *****************************
10010 rem * initalisierungs-routine   *
10020 rem *****************************
10030 print "*testcore1 / ratte 2020*";
10040 return
11000 rem *****************************
11010 rem * 1. version  punkt-routine *
11020 rem *---------------------------*
11030 rem * px = x-koordinate 0-79    *
11040 rem * py = y-koordinate 0-49    *
11050 rem * pm = 0=clr 1=set 2=inv    *
11060 rem * pm = 3=get (read only)    *
11070 rem *****************************
11080 if px<0 or px>79 then return
11090 if py<0 or py>49 then return
11100 let pa=int((px)/2)
11110 let pb=int((py)/2)
11120 let pe=(int((px+1)/2))-pa
11130 let pf=(int((py+1)/2))-pb
11140 let pg=pe+(pf*2):rem pixel0-3 out
11150 let pc=(pb*40)+pa
11160 let pd=peek(1024+pc)
11170 if pd=160then ph=1:pi=1:pj=1:pk=1
11180 if pd=254then ph=0:pi=1:pj=1:pk=1
11190 if pd=252then ph=1:pi=0:pj=1:pk=1
11200 if pd=98 then ph=0:pi=0:pj=1:pk=1
11210 if pd=251then ph=1:pi=1:pj=0:pk=1
11220 if pd=225then ph=0:pi=1:pj=0:pk=1
11230 if pd=127then ph=1:pi=0:pj=0:pk=1
11240 if pd=108then ph=0:pi=0:pj=0:pk=1
11250 if pd=236then ph=1:pi=1:pj=1:pk=0
11260 if pd=255then ph=0:pi=1:pj=1:pk=0
11270 if pd=97 then ph=1:pi=0:pj=1:pk=0
11280 if pd=123then ph=0:pi=0:pj=1:pk=0
11290 if pd=226then ph=1:pi=1:pj=0:pk=0
11300 if pd=124then ph=0:pi=1:pj=0:pk=0
11310 if pd=126then ph=1:pi=0:pj=0:pk=0
11320 if pd=32 then ph=0:pi=0:pj=0:pk=0
11330 if pg=0 then goto 11370
11340 if pg=1 then goto 11420
11350 if pg=2 then goto 11470
11360 if pg=3 then goto 11520
11370 if pm=0 then let ph=0
11380 if pm=1 then let ph=1
11390 if pm=2 then let ph=abs(ph-1)
11400 if pm=3 then let pm=ph:return
11410 goto 11560
11420 if pm=0 then let pi=0
11430 if pm=1 then let pi=1
11440 if pm=2 then let pi=abs(pi-1)
11450 if pm=3 then let pm=pi:return
11460 goto 11560
11470 if pm=0 then let pj=0
11480 if pm=1 then let pj=1
11490 if pm=2 then let pj=abs(pj-1)
11500 if pm=3 then let pm=pj:return
11510 goto 11560
11520 if pm=0 then let pk=0
11530 if pm=1 then let pk=1
11540 if pm=2 then let pk=abs(pk-1)
11550 if pm=3 then let pm=pk:return
11560 if ph=1 and pi=1 and pj=1 and pk=1 then let pd=160
11570 if ph=0 and pi=1 and pj=1 and pk=1 then let pd=254
11580 if ph=1 and pi=0 and pj=1 and pk=1 then let pd=252
11590 if ph=0 and pi=0 and pj=1 and pk=1 then let pd=98
11600 if ph=1 and pi=1 and pj=0 and pk=1 then let pd=251
11610 if ph=0 and pi=1 and pj=0 and pk=1 then let pd=225
11620 if ph=1 and pi=0 and pj=0 and pk=1 then let pd=127
11630 if ph=0 and pi=0 and pj=0 and pk=1 then let pd=108
11640 if ph=1 and pi=1 and pj=1 and pk=0 then let pd=236
11650 if ph=0 and pi=1 and pj=1 and pk=0 then let pd=255
11660 if ph=1 and pi=0 and pj=1 and pk=0 then let pd=97
11670 if ph=0 and pi=0 and pj=1 and pk=0 then let pd=123
11680 if ph=1 and pi=1 and pj=0 and pk=0 then let pd=226
11690 if ph=0 and pi=1 and pj=0 and pk=0 then let pd=124
11700 if ph=1 and pi=0 and pj=0 and pk=0 then let pd=126
11710 if ph=0 and pi=0 and pj=0 and pk=0 then let pd=32
11720 poke(1024+pc),pd
11730 return
```

</details>

<details>
<summary>Testcore2 &ndash; "jumpmonster" (net / netto 11 min 1.1 s)</summary>

The faster version with nested queries and `ON ... GOTO`: less clear, but about four times faster than Testcore1 in the benchmark. / Die schnellere Version mit geschachtelten Abfragen und `ON ... GOTO`: weniger übersichtlich, aber im Benchmark etwa viermal so schnell wie Testcore1.

```basic
10000 rem *****************************
10010 rem * initalisierungs-routine   *
10020 rem *****************************
10030 print "*testcore2 / ratte 2020*";
10040 return
11000 rem *****************************
11010 rem * punkt-routine jumpmonster *
11020 rem *---------------------------*
11030 rem * px = x-koordinate 0-79    *
11040 rem * py = y-koordinate 0-49    *
11050 rem * pm = 0=clr 1=set 2=inv    *
11060 rem * pm = 3=get (read only)    *
11070 rem *****************************
11080 if px<0 or px>79 then return
11090 if py<0 or py>49 then return
11100 let pa=int((px)/2)
11110 let pb=int((py)/2)
11120 let pc=((pb*40)+pa)+1024
11130 let pd=peek(pc)
11140 let pe=1:if px/2=pa then let pe=0
11150 let pf=1:if py/2=pb then let pf=0
11160 let pg=pe+(pf*2)
11170 if pd > 127 then goto 11230
11175 if pd > 108 then goto 11205
11180 if pd > 97  then goto 11195
11185 if pd > 32  then goto 11335
11190 goto 11285
11195 if pd > 98  then goto 11365
11200 goto 11405
11205 if pd > 124 then goto 11220
11210 if pd > 123 then goto 11305
11215 goto 11325
11220 if pd > 126 then goto 11375
11225 goto 11295
11230 if pd > 236 then goto 11260
11235 if pd > 225 then goto 11250
11240 if pd > 160 then goto 11385
11245 goto 11435
11250 if pd > 226 then goto 11355
11255 goto 11315
11260 if pd > 252 then goto 11275
11265 if pd > 251 then goto 11415
11270 goto 11395
11275 if pd > 254 then goto 11345
11280 goto 11425
11285 on pg goto 11452,11454,11456
11290 goto 11450
11295 on pg goto 11460,11462,11464
11300 goto 11458
11305 on pg goto 11468,11470,11472
11310 goto 11466
11315 on pg goto 11476,11478,11480
11320 goto 11474
11325 on pg goto 11484,11486,11488
11330 goto 11482
11335 on pg goto 11492,11494,11496
11340 goto 11490
11345 on pg goto 11500,11502,11504
11350 goto 11498
11355 on pg goto 11508,11510,11512
11360 goto 11506
11365 on pg goto 11516,11518,11520
11370 goto 11514
11375 on pg goto 11524,11526,11528
11380 goto 11522
11385 on pg goto 11532,11534,11536
11390 goto 11530
11395 on pg goto 11540,11542,11544
11400 goto 11538
11405 on pg goto 11548,11550,11552
11410 goto 11546
11415 on pg goto 11556,11558,11560
11420 goto 11554
11425 on pg goto 11564,11566,11568
11430 goto 11562
11435 on pg goto 11572,11574,11576
11440 goto 11570
11450 on pm goto 11610,11610,11580
11451 goto 11600
11452 on pm goto 11620,11620,11580
11453 goto 11600
11454 on pm goto 11640,11640,11580
11455 goto 11600
11456 on pm goto 11680,11680,11580
11457 goto 11600
11458 on pm goto 11610,11600,11590
11459 goto 11600
11460 on pm goto 11630,11630,11580
11461 goto 11610
11462 on pm goto 11650,11650,11580
11463 goto 11610
11464 on pm goto 11690,11690,11580
11465 goto 11610
11466 on pm goto 11630,11630,11580
11467 goto 11620
11468 on pm goto 11620,11600,11590
11469 goto 11600
11470 on pm goto 11660,11660,11580
11471 goto 11620
11472 on pm goto 11700,11700,11580
11473 goto 11620
11474 on pm goto 11630,11620,11590
11475 goto 11620
11476 on pm goto 11630,11610,11590
11477 goto 11610
11478 on pm goto 11670,11670,11580
11479 goto 11630
11480 on pm goto 11710,11710,11580
11481 goto 11630
11482 on pm goto 11650,11650,11580
11483 goto 11640
11484 on pm goto 11660,11660,11580
11485 goto 11640
11486 on pm goto 11640,11600,11590
11487 goto 11600
11488 on pm goto 11720,11720,11580
11489 goto 11640
11490 on pm goto 11650,11640,11590
11491 goto 11640
11492 on pm goto 11670,11670,11580
11493 goto 11650
11494 on pm goto 11650,11610,11590
11495 goto 11610
11496 on pm goto 11730,11730,11580
11497 goto 11650
11498 on pm goto 11670,11670,11580
11499 goto 11660
11500 on pm goto 11660,11640,11590
11501 goto 11640
11502 on pm goto 11660,11620,11590
11503 goto 11620
11504 on pm goto 11740,11740,11580
11505 goto 11660
11506 on pm goto 11670,11660,11590
11507 goto 11660
11508 on pm goto 11670,11650,11590
11509 goto 11650
11510 on pm goto 11670,11630,11590
11511 goto 11630
11512 on pm goto 11750,11750,11580
11513 goto 11670
11514 on pm goto 11690,11690,11580
11515 goto 11680
11516 on pm goto 11700,11700,11580
11517 goto 11680
11518 on pm goto 11720,11720,11580
11519 goto 11680
11520 on pm goto 11680,11600,11590
11521 goto 11600
11522 on pm goto 11690,11680,11590
11523 goto 11680
11524 on pm goto 11710,11710,11580
11525 goto 11690
11526 on pm goto 11730,11730,11580
11527 goto 11690
11528 on pm goto 11690,11610,11590
11529 goto 11610
11530 on pm goto 11710,11710,11580
11531 goto 11700
11532 on pm goto 11700,11680,11590
11533 goto 11680
11534 on pm goto 11740,11740,11580
11535 goto 11700
11536 on pm goto 11700,11620,11590
11537 goto 11620
11538 on pm goto 11710,11700,11590
11539 goto 11700
11540 on pm goto 11710,11690,11590
11541 goto 11690
11542 on pm goto 11750,11750,11580
11543 goto 11710
11544 on pm goto 11710,11630,11590
11545 goto 11630
11546 on pm goto 11730,11730,11580
11547 goto 11720
11548 on pm goto 11740,11740,11580
11549 goto 11720
11550 on pm goto 11720,11680,11590
11551 goto 11680
11552 on pm goto 11720,11640,11590
11553 goto 11640
11554 on pm goto 11730,11720,11590
11555 goto 11720
11556 on pm goto 11750,11750,11580
11557 goto 11730
11558 on pm goto 11730,11690,11590
11559 goto 11690
11560 on pm goto 11730,11650,11590
11561 goto 11650
11562 on pm goto 11750,11750,11580
11563 goto 11740
11564 on pm goto 11740,11720,11590
11565 goto 11720
11566 on pm goto 11740,11700,11590
11567 goto 11700
11568 on pm goto 11740,11660,11590
11569 goto 11660
11570 on pm goto 11750,11740,11590
11571 goto 11740
11572 on pm goto 11750,11730,11590
11573 goto 11730
11574 on pm goto 11750,11710,11590
11575 goto 11710
11576 on pm goto 11750,11670,11590
11577 goto 11670
11580 let pm=0:return
11590 let pm=1:return
11600 poke (pc), 32:return
11610 poke (pc),126:return
11620 poke (pc),124:return
11630 poke (pc),226:return
11640 poke (pc),123:return
11650 poke (pc), 97:return
11660 poke (pc),255:return
11670 poke (pc),236:return
11680 poke (pc),108:return
11690 poke (pc),127:return
11700 poke (pc),225:return
11710 poke (pc),251:return
11720 poke (pc), 98:return
11730 poke (pc),252:return
11740 poke (pc),254:return
11750 poke (pc),160:return
```

</details>

---

## Gallery / Galerie

### Screenshots

<!-- TODO: Screenshot der Benchmark-Auswertung und eines Zeichentests. Die Forenbilder zeigen eine politische Karikatur (US-Wahl 2020), neue Screenshots (z. B. aus VICE) wären neutraler. -->

### Photos / Fotos

<!-- TODO (optional): Foto eines echten C64 mit dem Testlauf. -->

---

## Downloads

<!-- TODO: Soll das D64 (tutmark.d64), cmpmark.prg und test.prg ins Archiv? Dann hier eine Tabelle mit Dateiname, Version, Datum, Quelle. Die Forenanhänge sind im öffentlichen Thread, ob sie noch abrufbar sind, ist nicht geprüft. -->

---

## References / Quellen

- forum64.de, BASIC section, thread "80 x 50 Pixel im Textmodus malen", started by me on 2020-09-27, until 2021-01-02: <https://www.forum64.de/index.php?thread/106531-80-x-50-pixel-im-textmodus-malen/> / forum64.de, Bereich BASIC, Thread „80 x 50 Pixel im Textmodus malen“, von mir begonnen am 2020-09-27, bis 2021-01-02
- forum64.de, ASM section, thread "universelles PETSCII Testprogramm (aus 80x50 Pixel im Textmode)", two posts on 2021-01-03: <https://www.forum64.de/index.php?thread/110076-universelles-petscii-testprogramm-aus-80x50-pixel-im-textmode/> / forum64.de, Bereich ASM, Thread „universelles PETSCII Testprogramm (aus 80x50 Pixel im Textmode)“, zwei Beiträge am 2021-01-03

<!-- TODO: Links nicht geprüft (forum64.de lässt automatisierte Zugriffe nicht zu), Texte wurden vom Autor als Archiv bereitgestellt. -->

---

## Notes / Hinweise

**EN:** Thanks to Kosmas, Neptun, JeeK, BIF, detlef, WTE and Squidward (R.I.P.) for their versions, measurements and pointers in the forum thread.

**DE:** Dank an Kosmas, Neptun, JeeK, BIF, detlef, WTE und Squidward (R.I.P.) für ihre Versionen, Messungen und Hinweise im Forenthread.

<!-- TODO: Dankesliste bestätigen. Waren Routinen anderer (Neptun, JeeK, Kosmas, BIF) im D64 als Cores enthalten? -->

---

<sub>Project page last updated / Seite zuletzt aktualisiert: 2026-12-15</sub>
