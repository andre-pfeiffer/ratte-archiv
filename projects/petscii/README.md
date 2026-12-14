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

<sub>Project page last updated / Seite zuletzt aktualisiert: 2026-12-14</sub>
