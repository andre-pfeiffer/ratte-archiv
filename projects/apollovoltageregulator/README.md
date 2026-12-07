# Apollo Voltage Regulator / Raising the 68060 supply voltage of the Apollo 4060 from 3.3 V to 3.5 V

> **EN:** Apollo Voltage Regulator is a small modification of the linear voltage regulator for the 68060 of the Apollo 4060 accelerator, which sits on a small extra adapter board: two solder bridges change the resistor divider at the TL431 reference, so the output voltage rises from 3.3 V to 3.5 V.
>
> **DE:** Apollo Voltage Regulator ist eine kleine Änderung am linearen Spannungsregler für den 68060 der Beschleunigerkarte Apollo 4060, der auf einem kleinen Extra-Adapter sitzt: Zwei Lötbrücken ändern den Spannungsteiler an der TL431-Referenz, sodass die Ausgangsspannung von 3,3 V auf 3,5 V steigt.

## Release Information / Eckdaten

| | |
|---|---|
| **Project start / Projektbeginn** | 2011-02 |
| **First release / Erste Veröffentlichung** | 2011-03-03 (A1K forum: the working modification with photos / die funktionierende Änderung mit Fotos) |
| **Latest version / Aktuelle Version** | – |
| **Platform / Plattform** | Amiga 4000 with Apollo 4060 (68060) / Amiga 4000 mit Apollo 4060 (68060) |
| **Type / Art** | Hardware (modification of an existing regulator circuit / Änderung einer bestehenden Reglerschaltung) |
| **Status** | Completed / Abgeschlossen |
| **Distribution / Verbreitung** | A1K forum thread |
| **License / Lizenz** | None needed: anyone can rebuild it / Keine nötig: Jeder kann es nachbauen |
| **Related projects / Verwandte Projekte** | [Apollo 4060 Overclocking](../apollo4060oc/) · [Thermal Mod](../thermalmod/) · [Apollo Fix](../apollofix/) |

<!-- TODO Übersicht (projects/README.md): Projektbeginn von 2011-03 auf 2011-02 ändern. -->

---

## English

### Overview

The Apollo 4060 is an accelerator board for the Amiga 4000 with a 68060 processor. The 68060 is supplied by a linear voltage regulator that makes 3.3 V from 5 V and sits on a small extra adapter board. Its output voltage is set by a TL431 reference (2.5 V) and a resistor divider (R2, R3 and R5 in the circuit sketch).

In this project I raised the output voltage of this regulator from 3.3 V to 3.5 V. No parts have to be replaced: two simple solder bridges put unused resistors of the existing resistor networks in parallel with a used one. With 3.3 V the overclocked CPU reached its limit at 80 MHz; with 3.5 V, 90 and 100 MHz also worked in my tests. The project is an important part of the Apollo 4060 overclocking, the thermal mods and the later Apollo Fix.

### Why it was made

I wanted to make the computer faster. For higher clock rates the 68060 can need a little more supply voltage than the 3.3 V the regulator delivers. The thread also shows other members' experience with this idea (see Project History). I originally aimed for 3.45 V and chose the solder-bridge solution because it needs no new parts and gets close to that value.

### Background

The circuit is a linear regulator with a TL431 as the voltage reference. The reference pin of the TL431 sits at 2.5 V (nominal). The output voltage follows from the divider:

`Uout = 2.5 V × (R2 + R3 + R5) / (R3 + R5)`

This formula and the check that the current into the reference pin can be neglected come from Doc in the forum thread. He also pointed out that the TL431 must stay within its datasheet limits if the resistors are made much larger. As a sketch of the circuit I used a figure taken from the MC68060 User's Manual (chapter 11), labelled "Apollo 68040 to 68060 voltage adaptor".

### Project History

On 26 February 2011 I asked in the A1K forum how the reference of the TL431 is calculated from R2, R3 and R5, because I wanted to change the circuit to 3.45 V. Evillord68 remarked that he had also raised the voltage on his Aone G4 so that it runs stably at 933 MHz. Doc explained the calculation and the limits of the TL431 reference current. He also suggested, for the more daring, to replace one of the three silicon diodes with a Schottky diode.

On 27 February I asked whether R5 = 1.65 kΩ would be a problem. Doc found it fine on paper (about 3.44 V), with roughly 1 mA through the divider and 2 to 4 µA into the reference pin.

On 28 February I examined the original regulator. R3 and R5 are made of three 1 kΩ resistors (one for R3, two for R5). Next to them, R2 and R4 are 1 kΩ each, and the middle resistor of that row is not connected. If I put the middle resistor of the R3/R5 row in parallel with the unused one, R5 becomes 1.5 kΩ, the R3/R5 chain 2.5 kΩ instead of 3 kΩ, and the circuit should give 3.5 V. On 1 March Doc confirmed that: about 3.5 V nominal, and the cross current is far smaller than the current in the divider (roughly 1:250). He recommended measuring the resistor chain with a multimeter before and after the change and testing the circuit without load before connecting it to the Apollo.

The same day Musicman reported from his own experiments that a little more voltage did not let his 060 run any faster, only warmer. On his board 85 MHz was the end; it was 100 % stable at 66 MHz. I replied that his P5 card seems to be limited by something else, and that my Apollo ran stably at 80 MHz. I wanted to wait for the heatsink before running it at 80 MHz permanently.

On 3 March 2011 I posted photos of the result: the solder-bridge fix works, and the voltage went from 3.3 V to 3.5 V. The remaining equipment from Conrad, a multimeter, was still missing at that point. I checked the raised voltage with my multimeter. The overclocking tests ran throughout early 2011: with 3.3 V, 80 MHz was the limit, and with 3.5 V, 90 MHz and 100 MHz also worked. Doc called the solution really clever; he would have soldered an additional 1 kΩ resistor on top, even though one was close at hand.

<!-- TODO: Die Beschriftung der Skizze ("Apollo 68040 to 68060 voltage adaptor") ist im Vorschaubild schlecht lesbar. Autor bestätigt: Es geht um einen 68060 auf der Apollo 4060. -->

### Technical Description

The change affects only the resistor networks of the regulator:

| Item | Original | After the change |
|---|---|---|
| R2 | 1 kΩ | 1 kΩ (unchanged) |
| R3 | 1 kΩ | 1 kΩ (unchanged) |
| R5 | 2 × 1 kΩ in series = 2 kΩ | 1 kΩ + (1 kΩ ∥ 1 kΩ) = 1.5 kΩ |
| R3 + R5 | 3 kΩ | 2.5 kΩ |
| Output voltage | 3.3 V | about 3.5 V |

1. The middle resistor of the R3/R5 row is put in parallel with the unused resistor of the R2/R4 row.
2. This takes two simple solder bridges and no new parts.
3. The reference stays at 2.5 V, so the output voltage rises with the smaller lower part of the divider.

Doc's further advice from the thread, which I did not implement (as far as the thread shows):

- With much higher current (my sketch says 2 A at the output), 100 µF at the input and/or output would keep the ripple small. Larger capacitors raise the inrush current, which may need a limit such as 0.1 Ω in series at the input.
- A switching regulator is not a good first attempt, because the switching frequency shows up everywhere in hobby builds.
- A Schottky diode instead of one of the three silicon diodes would raise the minimum output voltage to about 3.4 V (Doc's estimate, which he called rather tight).

<!-- TODO: Abgeleitetes (aus den Beiträgen gerechnet, bitte prüfen): R5 vorher 2 kΩ, nachher 1,5 kΩ; Tabellenwerte; "reference stays at 2.5 V". Die Herkunft der Doc-Formel steht im Thread. -->

### Features

- Raises the 68060 supply voltage from 3.3 V to 3.5 V
- Two solder bridges, no new parts
- Overclocking up to 100 MHz in my tests (with 3.3 V, 80 MHz was the limit)
- Can be undone by removing the bridges *(derived, to be confirmed)*
- Can be checked with a multimeter before and after the change

### Requirements

- Amiga 4000 with an Apollo 4060 and a 68060
- Soldering skills and a multimeter
- The small extra adapter board with the regulator. The resistor values I found (three 1 kΩ for R3 and R5, 1 kΩ each for R2 and R4) apply to all regulators of this kind.

### Installation and Usage

1. Measure the resistor chain R3/R5 with a multimeter and note the value.
2. Solder the two bridges as described above.
3. Measure the chain again, it should now be about 2.5 kΩ.
4. Test the regulator without load and measure the output voltage before connecting it to the Apollo.

The position of the solder bridges is marked in red in the photos in the gallery.

<!-- TODO: Reihenfolge der Schritte vom Autor bestätigen lassen. Die Schritte sind aus den Hinweisen im Thread (Doc, 2011-03-01) abgeleitet. -->

**Safety.** The change raises the supply voltage of an expensive processor. Please be careful, test the regulator without load first, and only do it if you know what you are doing. As always, I accept no liability for damage.

### Known Limitations

- A higher voltage does not automatically allow a higher clock rate. Musicman saw no gain on his 060 card and a warmer CPU; in my tests with the Apollo it was different.
- 3.5 V is slightly above the 3.45 V I first aimed for.
- The output voltage was checked with a multimeter only. Measurements of temperature or current are not documented.
- Resistor tolerances shift the real output voltage.

### Version History

| Version | Date | Notes |
|---------|------|-------|
| – | 2011-03-03 | Solder-bridge modification confirmed: 3.3 V became 3.5 V |
| – | Early 2011 | Overclocking tests: with 3.3 V 80 MHz was the limit, with 3.5 V 90 and 100 MHz also worked |

---

## Deutsch

### Übersicht

Die Apollo 4060 ist eine Beschleunigerkarte für den Amiga 4000 mit 68060-Prozessor. Den 68060 versorgt ein linearer Spannungsregler, der aus 5 V die Spannung 3,3 V macht und auf einem kleinen Extra-Adapter sitzt. Seine Ausgangsspannung bestimmen eine TL431-Referenz (2,5 V) und ein Widerstandsteiler (R2, R3 und R5 in der Schaltungsskizze).

In diesem Projekt habe ich die Ausgangsspannung des Reglers von 3,3 V auf 3,5 V erhöht. Es müssen keine Bauteile getauscht werden: Zwei einfache Lötbrücken schalten ungenutzte Widerstände der vorhandenen Widerstandsnetzwerke parallel zu einem benutzten. Mit 3,3 V war bei der übertakteten CPU bei 80 MHz Schluss; mit 3,5 V gingen in meinen Tests auch 90 und 100 MHz. Das Projekt ist ein wichtiger Bestandteil der Apollo-4060-Übertaktung, der Thermal Mods und des später folgenden Apollo Fix.

### Warum es entstand

Ich wollte den Rechner schneller machen. Für höhere Taktraten kann der 68060 etwas mehr Versorgungsspannung brauchen als die 3,3 V, die der Regler liefert. Der Thread zeigt auch die Erfahrungen anderer Mitglieder mit dieser Idee (siehe Projektgeschichte). Ursprünglich wollte ich 3,45 V und wählte die Lötbrückenlösung, weil sie ohne neue Bauteile auskommt und diesem Wert nahekommt.

### Hintergrund

Die Schaltung ist ein linearer Regler mit einem TL431 als Spannungsreferenz. Der Referenzpin des TL431 liegt nominell auf 2,5 V. Die Ausgangsspannung ergibt sich aus dem Teiler:

`Uaus = 2,5 V × (R2 + R3 + R5) / (R3 + R5)`

Diese Formel und die Prüfung, dass der Strom in den Referenzpin vernachlässigt werden kann, stammen von Doc aus dem Forenthread. Er wies auch darauf hin, dass der TL431 innerhalb seiner Datenblattgrenzen bleiben muss, wenn man die Widerstände deutlich größer macht. Als Skizze der Schaltung habe ich eine Abbildung aus dem MC68060 User's Manual (Kapitel 11) verwendet, beschriftet mit „Apollo 68040 to 68060 voltage adaptor“.

### Projektgeschichte

Am 26. Februar 2011 fragte ich im A1K-Forum, wie sich die Referenz des TL431 aus R2, R3 und R5 berechnet, weil ich die Schaltung auf 3,45 V ändern wollte. Evillord68 bemerkte, dass er bei seinem Aone G4 ebenfalls die Spannung erhöht hat, damit er stabil mit 933 MHz läuft. Doc erklärte die Berechnung und die Grenzen des Referenzstroms am TL431. Außerdem schlug er für Mutigere vor, eine der drei Silizium-Dioden durch eine Schottky-Diode zu ersetzen.

Am 27. Februar fragte ich, ob etwas gegen R5 = 1,65 kΩ spricht. Doc fand das rechnerisch in Ordnung (etwa 3,44 V), bei knapp 1 mA durch den Teiler und 2 bis 4 µA in den Referenzpin.

Am 28. Februar untersuchte ich den originalen Regler. R3 und R5 bestehen aus drei 1-kΩ-Widerständen (einer für R3, zwei für R5). Daneben sind R2 und R4 mit je 1 kΩ, und der mittlere Widerstand dieser Reihe ist nicht beschaltet. Schalte ich den mittleren Widerstand der R3/R5-Reihe parallel zum unbenutzten, wird R5 zu 1,5 kΩ, die R3/R5-Reihe hat 2,5 kΩ statt 3 kΩ, und die Schaltung sollte 3,5 V liefern. Am 1. März bestätigte Doc das: nominell etwa 3,5 V, und der Querstrom ist weit kleiner als der Strom im Teiler (etwa 1:250). Er empfahl, die Widerstandsreihe vorher und nachher mit dem Multimeter zu messen und die Schaltung vor dem Anschluss an die Apollo ohne Last zu testen.

Am selben Tag berichtete Musicman aus eigenen Versuchen, dass etwas mehr Spannung seinen 060 nicht schneller laufen ließ, sondern nur wärmer. Auf seiner Karte war bei 85 MHz Schluss, zu 100 % stabil lief sie mit 66 MHz. Ich antwortete, dass seine P5-Karte offenbar von etwas anderem begrenzt wird und dass meine Apollo stabil mit 80 MHz läuft. Ich wollte den Kühler abwarten, bevor ich sie dauerhaft mit 80 MHz betreibe.

Am 3. März 2011 postete ich Fotos des Ergebnisses: Der Lötbrückenfix funktioniert, aus 3,3 V wurden 3,5 V. Das restliche Material von Conrad, ein Multimeter, fehlte zu diesem Zeitpunkt noch. Ich prüfte die erhöhte Spannung mit meinem Multimeter. Die Übertaktungstests liefen während der gesamten Zeit Anfang 2011: Mit 3,3 V war bei 80 MHz Schluss, mit 3,5 V gingen auch 90 MHz und 100 MHz. Doc nannte die Lösung wirklich clever; er hätte einen zusätzlichen 1-kΩ-Widerstand drangelötet, obwohl einer in Reichweite liegt.

### Technische Beschreibung

Die Änderung betrifft nur die Widerstandsnetzwerke des Reglers:

| Teil | Original | Nach der Änderung |
|---|---|---|
| R2 | 1 kΩ | 1 kΩ (unverändert) |
| R3 | 1 kΩ | 1 kΩ (unverändert) |
| R5 | 2 × 1 kΩ in Reihe = 2 kΩ | 1 kΩ + (1 kΩ ∥ 1 kΩ) = 1,5 kΩ |
| R3 + R5 | 3 kΩ | 2,5 kΩ |
| Ausgangsspannung | 3,3 V | etwa 3,5 V |

1. Der mittlere Widerstand der R3/R5-Reihe wird parallel zum ungenutzten Widerstand der R2/R4-Reihe geschaltet.
2. Dafür genügen zwei einfache Lötbrücken, neue Bauteile sind nicht nötig.
3. Die Referenz bleibt bei 2,5 V, die Ausgangsspannung steigt also mit dem kleineren unteren Teil des Teilers.

Weitere Hinweise von Doc aus dem Thread, die ich (soweit der Thread zeigt) nicht umgesetzt habe:

- Bei deutlich höherem Strom (meine Skizze nennt 2 A am Ausgang) würden 100 µF am Eingang und/oder Ausgang den Ripple klein halten. Größere Kondensatoren erhöhen den Einschaltstrom, den man gegebenenfalls begrenzen muss, etwa mit 0,1 Ω in Reihe am Eingang.
- Ein Schaltregler ist als erster Versuch nicht geeignet, weil die Schaltfrequenz bei Hobbyaufbauten überall durchkommt.
- Eine Schottky-Diode statt einer der drei Silizium-Dioden würde die Mindest-Ausgangsspannung auf etwa 3,4 V anheben (Docs Schätzung, die er selbst als recht knapp bezeichnete).

### Funktionen

- Erhöht die 68060-Versorgungsspannung von 3,3 V auf 3,5 V
- Zwei Lötbrücken, keine neuen Bauteile
- Übertaktung bis 100 MHz in meinen Tests (mit 3,3 V war bei 80 MHz Schluss)
- Lässt sich durch Entfernen der Brücken rückgängig machen *(abgeleitet, noch zu bestätigen)*
- Mit dem Multimeter vor und nach der Änderung prüfbar

### Voraussetzungen

- Amiga 4000 mit Apollo 4060 und 68060
- Lötkenntnisse und ein Multimeter
- Der kleine Extra-Adapter mit dem Regler. Die Widerstandswerte, die ich gefunden habe (dreimal 1 kΩ für R3 und R5, je 1 kΩ für R2 und R4), gelten für alle Regler dieser Art.

### Installation und Verwendung

1. Die Widerstandsreihe R3/R5 mit dem Multimeter messen und den Wert notieren.
2. Die beiden Lötbrücken wie oben beschrieben setzen.
3. Die Reihe erneut messen, sie sollte jetzt etwa 2,5 kΩ haben.
4. Den Regler ohne Last testen und die Ausgangsspannung messen, bevor er an die Apollo angeschlossen wird.

Die Lage der Lötbrücken ist in den Fotos in der Galerie rot markiert.

**Sicherheit.** Die Änderung erhöht die Versorgungsspannung eines teuren Prozessors. Bitte Vorsicht, den Regler zuerst ohne Last testen und nur nachbauen, wenn man weiß, was man tut. Ich übernehme wie immer keine Haftung für Schäden.

### Bekannte Einschränkungen

- Mehr Spannung erlaubt nicht automatisch einen höheren Takt. Musicman sah bei seiner 060-Karte keinen Gewinn und eine wärmere CPU; bei meinen Tests mit der Apollo war es anders.
- 3,5 V liegen etwas über den 3,45 V, die ich zuerst anpeilte.
- Die Ausgangsspannung wurde nur mit dem Multimeter geprüft. Messwerte zu Temperatur oder Strom sind nicht dokumentiert.
- Widerstandstoleranzen verschieben die tatsächliche Ausgangsspannung.

### Versionsgeschichte

| Version | Datum | Beschreibung |
|---------|-------|--------------|
| – | 2011-03-03 | Lötbrückenänderung bestätigt: Aus 3,3 V wurden 3,5 V |
| – | Anfang 2011 | Übertaktungstests: Mit 3,3 V war bei 80 MHz Schluss, mit 3,5 V gingen auch 90 und 100 MHz |

---

## Hardware Documentation / Hardware-Dokumentation

| Item / Inhalt | Link |
|---|---|
| Schematic / Schaltplan | Figure 11-1 of the MC68060 User's Manual (not reproduced here); sketch with Apollo labelling: <https://www.a1k.org/forum/index.php?attachments/35766/> / Abbildung 11-1 des MC68060 User's Manual (hier nicht wiedergegeben); Skizze mit Apollo-Beschriftung: <https://www.a1k.org/forum/index.php?attachments/35766/> |
| Parts list / Stückliste | R2, R4: 1 kΩ; R3: 1 kΩ; R5: 2 × 1 kΩ (original) / R2, R4: 1 kΩ; R3: 1 kΩ; R5: 2 × 1 kΩ (Original) |
| Board photos / Platinenfotos | See Gallery / siehe Galerie; originals in the forum thread / Originale im Forenthread: <https://www.a1k.org/forum/index.php?attachments/35879/> (original regulator / originaler Regler), <https://www.a1k.org/forum/index.php?attachments/35948/>, <https://www.a1k.org/forum/index.php?attachments/35949/>, <https://www.a1k.org/forum/index.php?attachments/35950/> (modification / Änderung) |

<!-- Die Abbildung aus dem MC68060 User's Manual nicht ins Repo kopieren (Urheberrecht). -->

---

## Gallery / Galerie

### Photos / Fotos

![Adapter board with the regulator, top side, the changed resistor area marked in red (2011)](images/adapter-top-2011.jpg)
*Adapter board with the regulator, top side, the changed resistor area marked in red, 2011 / Adapter mit dem Regler, Oberseite, der geänderte Widerstandsbereich rot markiert, 2011*

![Adapter board, underside, the position of the solder bridges marked in red (2011)](images/adapter-underside-1-2011.jpg)
*Adapter board, underside, position of the solder bridges marked in red, 2011 / Adapter, Unterseite, Lage der Lötbrücken rot markiert, 2011*

![Adapter board, underside, second view with the solder bridges marked in red (2011)](images/adapter-underside-2-2011.jpg)
*Adapter board, underside, second view, 2011 / Adapter, Unterseite, zweite Ansicht, 2011*

---

## References / Quellen

- A1K forum, thread "Power Regulator 5v -> 3.3v ändern auf 3.45v?" (26 February to 4 March 2011): 

<https://www.a1k.org/forum/index.php?threads/25866/>

- MC68060 User's Manual (NXP), chapter 11, Figure 11-1 "Linear Voltage Regulator Solution" (as copied into the thread): 

<https://www.nxp.com/docs/en/data-sheet/MC68060UM.pdf>

- TL431, TL432 Precision Programmable Reference, datasheet (Rev. S), Texas Instruments: 

<https://www.ti.com/lit/ds/symlink/tl431.pdf>

---

## Notes / Hinweise

**EN:** Thanks to Doc (calculation, limits of the TL431 reference, advice on test, capacitors and inrush current), Evillord68 (experience with raised voltage on his Aone G4) and Musicman (experience with a raised voltage on his 060 card).

**DE:** Dank an Doc (Berechnung, Grenzen der TL431-Referenz, Hinweise zu Test, Kondensatoren und Einschaltstrom), Evillord68 (Erfahrung mit erhöhter Spannung bei seinem Aone G4) und Musicman (Erfahrung mit erhöhter Spannung bei seiner 060-Karte).

---

<sub>Project page last updated / Seite zuletzt aktualisiert: 2026-12-07</sub>
