# Thermal Mod / Improved cooling and thermal optimisation

> **EN:** Thermal Mod is the collection of cooling measures in my Amiga 4000: additional 60 mm fans, above all the yellow fan at the expansion port, and an overhauled power supply with a quieter, more efficient fan. Both improved the airflow inside the case.
>
> **DE:** Thermal Mod ist die Sammlung der Kühlungsmaßnahmen in meinem Amiga 4000: zusätzliche 60-mm-Lüfter, vor allem der gelbe Lüfter am Expansionport, und ein überarbeitetes Netzteil mit leiserem, effizienterem Lüfter. Beides hat den Luftstrom im Gehäuse verbessert.

## Release Information / Eckdaten

| | |
|---|---|
| **Project start / Projektbeginn** | 2009-07 |
| **First release / Erste Veröffentlichung** | No release package; described in the A1K forum from 2009-07 / Kein Download; im A1K-Forum beschrieben ab 2009-07 |
| **Latest version / Aktuelle Version** | No version numbers; last rework 2012 / Keine Versionsnummern; letzte Überarbeitung 2012 |
| **Platform / Plattform** | Amiga 4000 |
| **Type / Art** | Hardware (modification / Umbau) |
| **Status** | Completed / Abgeschlossen |
| **Distribution / Verbreitung** | A1K forum (showcase thread with photos); no download / A1K-Forum (Showroom-Thread mit Fotos); kein Download |
| **License / Lizenz** | Free to use, anyone may rebuild it / Frei verwendbar, Nachbau erlaubt |
| **Related projects / Verwandte Projekte** | [Apollo 4060 Overclocking](../apollo4060oc/) · [Apollo Voltage Regulator](../apollovoltageregulator/) |

<!-- TODO: Projektbeginn 2009-07 (Gesamtzeitraum, vom Autor bestätigt). Die Übersicht nennt noch 2012-05 und muss vom Hauptchat angepasst werden. -->

---

## English

### Overview

Thermal Mod is the name I give to all cooling measures in my Amiga 4000. The machine is densely equipped, and the combination of the Mediator PCI bridge and the Radeon graphics card produces noticeable heat. The A4000 has no real cooling concept of its own, and the Zorro slots lie sheltered from any airflow.

Over several years I added fans and holders. In March 2011 I overhauled the power supply and gave the 68060 processor an active cooler, where it had had no cooling before. In 2012 I reworked the whole cooling once more. The two most important parts are the yellow fan at the expansion port, which means the area of the plug-in cards at the expansion slots, and the overhauled power supply. Both improved the airflow in the case, and the temperatures I measured during operation fell clearly. Today the Amiga 4000 has three fans: one in the power supply, one on the CPU and the yellow one at the expansion port. In addition, the MACH chips of the Apollo card carry passive heatsinks.

### Why it was made

The question was simple: how do I get enough air through a case that was never designed for such cards, with simple means and without making the computer loud?

Thermal Mod is my own development. The holders are self-built from wood and galvanized steel sheet. It is not a replica of a known solution, and it is not a joke.

### Background

In July 2009, after I had fitted the Mediator and the Radeon, the machine produced noticeable heat. In the forum I wrote that the Amiga has no usable cooling concept, because the Zorro slots lie so sheltered from the wind. That was the starting point for all the cooling work described here.

### Project History

**July 2009 (project start).** The Mediator/Radeon combination heated the case. I added a first extra 60 mm fan on a holder that I bent from 0.5 mm galvanized steel sheet. At first the Amiga 4000 got really hot, so I jokingly called it my oven, the fan arrangement my "convection oven", and the fans "oven fans". That is only a joke: the fans do not come from an oven. It helped somewhat, and I asked myself whether I could close the lid now.

**April 2010.** I fixed the Indivision mechanically below the Mediator bridge with a self-adhesive felt pad (3 mm), cut to shape and placed so that no heat build-up can occur.

**March 2011.** I overhauled the power supply: I took it apart completely, cleaned it, and replaced its fan with a quieter and more efficient model. More airflow at less noise was the goal, and in the forum I reported that the loud power supply was finally quiet. In the same month the 68060 processor received an active cooler. Before that it had no cooling at all.

**May 2012.** On 27 May 2012 the Indivision AGA MK2 went into the machine. My extra fan got in its way, so I had to modify it. A few days later, on 30 May 2012, I showed the result: the yellow expansion-port fan. The holder is an L-shaped piece of wood for fretsaw work, painted glossy yellow, with fixings made of 0.6 mm galvanized sheet. The 6 mm holes in the wood are for mounting the 60 mm fan. The fan runs on 12 V.

**2012.** I reworked the whole cooling of the Amiga 4000 once more. The yellow expansion-port fan and the power supply I had overhauled in 2011 were the most important parts. Both improved the airflow in the case.

**3 June 2012.** The showcase thread in the A1K forum was closed and continued in a new thread for the machine with the 68060 at 100 MHz.

### Technical Description

**Expansion-port fan.** A 60 mm Cooler Master fan (marked cm12v) stands upright on the side facing the expansion ports, mounted on the L-shaped DIY holder. It blows toward the card slots, which means into the area of the plug-in cards. It runs on 12 V taken from the power supply. The holder is an L-shaped piece of wood, painted yellow, with sheet-metal fixings. The 6 mm holes in it are for mounting the fan. Its job is to improve the airflow in the slot area, which lies sheltered from the wind in the original case.

**Power supply (March 2011).** I disassembled the power supply completely and cleaned it. The old fan was a loud, poor MaxFlow 8025D1 (12 V, 0.16 A, 80 mm). I replaced it with an Akasa fan of the same size (80 mm). I can no longer read the model of the Akasa fan; it may be a DFS8025L12, but I am not certain. The result is more airflow at lower noise.

**Processor cooling (March 2011).** The 68060 processor received an active cooler: a small fan with a heatsink, similar to those on the Pentium 1, glued onto the CPU. Before that it had no cooling.

**Apollo MACH chips.** The three MACH chips of the Apollo 4060 card carry passive heatsinks (cooling fins). In July 2016 I listed cooling as the sixth of my conditions for running the Apollo 4060 at 100 MHz ("for my conscience"). The other conditions were good RAM, a 68060 of the last mask, a tolerant mainboard, MACH chips of the right type and the modified voltage regulator. More about this in [Apollo 4060 Overclocking](../apollo4060oc/).

**Measurements.** I measured temperatures during operation, and the machine became clearly cooler. I no longer have the values.

### Features

- Additional 60 mm fans on 12 V, powered from the power supply
- Yellow expansion-port fan in the area of the plug-in cards
- Overhauled power supply with a quieter, more efficient fan
- Active cooler for the 68060 processor, which had no cooling before
- Passive heatsinks on the three MACH chips of the Apollo card
- Three fans in total: power supply, CPU and expansion port
- Better airflow in the case, clearly lower temperatures in operation
- Self-built holders from wood and galvanized steel sheet

### Requirements

- Amiga 4000
- 60 mm fans for 12 V
- A 12 V supply (I use the power supply of the Amiga)

### Known Limitations

- The measured temperatures were not saved, so there are no before-and-after values.
- The types of the earlier 60 mm fans and the model of the power supply are not documented, and the model of the new power supply fan can no longer be read. The same applies to the date and type of the passive heatsinks on the MACH chips.
- This page describes what I did. It is not a step-by-step building guide.

---

## Deutsch

### Übersicht

Thermal Mod nenne ich alle Kühlungsmaßnahmen in meinem Amiga 4000. Der Rechner ist dicht bestückt, und die Kombination aus Mediator-PCI-Bridge und Radeon-Grafikkarte erzeugt spürbar Wärme. Der A4000 hat kein eigenes brauchbares Kühlkonzept, und die Zorro-Slots liegen windgeschützt.

Über mehrere Jahre habe ich Lüfter und Halterungen ergänzt. Im März 2011 habe ich das Netzteil überarbeitet und der 68060-CPU einen aktiven Kühler gegeben, wo sie vorher ohne Kühlung lief. 2012 habe ich die gesamte Kühlung noch einmal überarbeitet. Die beiden wichtigsten Teile sind der gelbe Lüfter am Expansionport, gemeint ist der Bereich der Steckkarten bei den Erweiterungssteckplätzen, und das überarbeitete Netzteil. Beides hat den Luftstrom im Gehäuse verbessert, und die im Betrieb gemessenen Temperaturen sanken deutlich. Heute hat der Amiga 4000 drei Lüfter: einen im Netzteil, einen auf der CPU und den gelben am Expansionport. Zusätzlich tragen die MACH-Chips der Apollo-Karte passive Kühlrippen.

### Warum es entstand

Die Frage war einfach: Wie bekomme ich genügend Luft durch ein Gehäuse, das nie für solche Karten gedacht war, mit einfachen Mitteln und ohne dass der Rechner laut wird?

Thermal Mod ist meine eigene Entwicklung. Die Halterungen sind selbst gebaut aus Holz und verzinktem Stahlblech. Es ist kein Nachbau einer bekannten Lösung und auch kein Scherz.

### Hintergrund

Im Juli 2009, nachdem ich Mediator und Radeon eingebaut hatte, erzeugte der Rechner spürbar Wärme. Im Forum schrieb ich, dass der Amiga kein brauchbares Kühlkonzept hat, weil die Zorro-Slots so windgeschützt liegen. Das war der Ausgangspunkt für alle hier beschriebenen Kühlungsarbeiten.

### Projektgeschichte

**Juli 2009 (Projektbeginn).** Die Kombination aus Mediator und Radeon heizte das Gehäuse auf. Ich habe einen ersten zusätzlichen 60-mm-Lüfter auf einem Halter eingebaut, den ich aus 0,5 mm verzinktem Stahlblech gebogen habe. Der Amiga 4000 wurde anfangs richtig heiß, deshalb nannte ich ihn scherzhaft meinen Backofen, die Lüfteranordnung meinen „Umluftbackofen“ und die Lüfter „Backofen-Lüfter“. Das ist nur ein Scherz: Die Lüfter stammen nicht aus einem Backofen. Es brachte etwas Besserung, und ich fragte mich, ob ich den Deckel jetzt schließen kann.

**April 2010.** Den Indivision habe ich mit einem selbstklebenden Filzpad (3 mm) mechanisch unter der Mediator-Bridge fixiert. Das Pad habe ich zurechtgeschnitten und so platziert, dass kein Hitzestau entstehen kann.

**März 2011.** Ich habe das Netzteil überarbeitet: komplett zerlegt, gereinigt und den Lüfter gegen ein leiseres und effizienteres Modell getauscht. Mehr Luftstrom bei weniger Lärm war das Ziel, und im Forum meldete ich, dass das laute Netzteil endlich leise war. Im selben Monat bekam die 68060-CPU einen aktiven Kühler. Vorher hatte sie gar keine Kühlung.

**Mai 2012.** Am 27. Mai 2012 kam der Indivision AGA MK2 in den Rechner. Mein Zusatzlüfter kam ihm ins Gehege, ich musste ihn also modifizieren. Wenige Tage später, am 30. Mai 2012, habe ich das Ergebnis gezeigt: den gelben Expansionport-Lüfter. Der Halter ist ein L-förmiges Stück Holz für Laubsägearbeiten, glänzend gelb lackiert, mit Befestigungen aus 0,6 mm verzinktem Blech. Die 6-mm-Bohrungen im Holz dienen der Montage des 60-mm-Lüfters. Der Lüfter läuft mit 12 V.

**2012.** Ich habe die gesamte Kühlung des Amiga 4000 noch einmal überarbeitet. Der gelbe Expansionport-Lüfter und das 2011 überarbeitete Netzteil waren die wichtigsten Teile. Beides hat den Luftstrom im Gehäuse verbessert.

**3. Juni 2012.** Der Showroom-Thread im A1K-Forum wurde geschlossen und in einem neuen Thread für den Rechner mit der 68060 bei 100 MHz fortgesetzt.

### Technische Beschreibung

**Expansionport-Lüfter.** Ein 60-mm-Lüfter von Cooler Master (Aufdruck cm12v) steht hochkant an der Seite zu den Expansionports, montiert an der L-förmigen Halterung zum Selbstbauen. Er bläst Richtung Steckplätze, also in den Bereich der Steckkarten. Er läuft mit 12 V aus dem Netzteil. Der Halter ist ein L-förmiges Stück Holz, gelb lackiert, mit Befestigungen aus Blech. Die 6-mm-Bohrungen darin dienen der Montage des Lüfters. Er soll den Luftstrom im Slotbereich verbessern, der im Originalgehäuse windgeschützt liegt.

**Netzteil (März 2011).** Ich habe das Netzteil komplett zerlegt und gereinigt. Der alte Lüfter war ein lauter, schlechter MaxFlow 8025D1 (12 V, 0,16 A, 80 mm). Ich habe ihn gegen einen Akasa-Lüfter gleicher Baugröße (80 mm) getauscht. Das Modell des Akasa-Lüfters kann ich nicht mehr lesen, vielleicht ist es ein DFS8025L12, sicher bin ich nicht. Das Ergebnis ist mehr Luftstrom bei geringerer Lautstärke.

**Prozessorkühlung (März 2011).** Die 68060-CPU bekam einen aktiven Kühler: ein kleiner Lüfter mit Kühlkörper, ähnlich wie beim Pentium 1, auf die CPU aufgeklebt. Vorher hatte sie keine Kühlung.

**Apollo-MACH-Chips.** Die drei MACH-Chips der Apollo-4060-Karte tragen passive Kühlrippen. Im Juli 2016 habe ich Kühlung als sechste meiner Bedingungen genannt, um die Apollo 4060 mit 100 MHz zu betreiben („fürs Gewissen“). Die anderen Bedingungen waren gute RAMs, eine 68060 der letzten Maske, ein toleranter Rechner, MACH-Chips vom richtigen Typ und der modifizierte Spannungsregler. Mehr dazu bei [Apollo 4060 Overclocking](../apollo4060oc/).

**Messungen.** Ich habe im Betrieb Temperaturen gemessen, und der Rechner wurde deutlich kühler. Die Werte habe ich nicht mehr.

### Funktionen

- Zusätzliche 60-mm-Lüfter an 12 V, versorgt aus dem Netzteil
- Gelber Expansionport-Lüfter im Bereich der Steckkarten
- Überarbeitetes Netzteil mit leiserem, effizienterem Lüfter
- Aktiver Kühler für die 68060-CPU, die vorher ungekühlt war
- Passive Kühlrippen auf den drei MACH-Chips der Apollo-Karte
- Insgesamt drei Lüfter: Netzteil, CPU und Expansionport
- Besserer Luftstrom im Gehäuse, im Betrieb deutlich niedrigere Temperaturen
- Selbst gebaute Halterungen aus Holz und verzinktem Stahlblech

### Voraussetzungen

- Amiga 4000
- 60-mm-Lüfter für 12 V
- Eine 12-V-Versorgung (ich nutze das Netzteil des Amiga)

### Bekannte Einschränkungen

- Die gemessenen Temperaturen wurden nicht gespeichert, es gibt also keine Werte vorher und nachher.
- Die Typen der früheren 60-mm-Lüfter und das Modell des Netzteils sind nicht dokumentiert, und das Modell des neuen Netzteillüfters ist nicht mehr lesbar. Dasselbe gilt für Datum und Typ der passiven Kühlrippen auf den MACH-Chips.
- Diese Seite beschreibt, was ich gemacht habe. Sie ist keine Bauanleitung Schritt für Schritt.

---

## Gallery / Galerie

### Photos / Fotos

<!-- TODO: Fotos nachreichen, Ablage in images/:
- Gelber Expansionport-Lüfter im geöffneten A4000 (2012). Im Forum ist nur eine kleine Vorschau (IMG_8137) sichtbar, das Original wird gebraucht.
- Netzteil zerlegt und gereinigt, alter und neuer Lüfter im Vergleich.
- Aktiver Kühler auf der 68060.
- Passive Kühlrippen auf den MACH-Chips der Apollo.
- Optional: Gesamtansicht der Kühlung im Gehäuse. -->

---

## References / Quellen

- A1K forum, showcase thread "A4000D - Blizzard4030 - Cybervision64 4MB (Ratte)", 

<https://www.a1k.org/forum/index.php?threads/11780/>

  - Post #38, 2009-07-07, first extra fan: 
  
  <https://www.a1k.org/forum/index.php?threads/11780/post-267099>
  
  - Post #43, 2010-04-02, felt pad under the Mediator bridge: 
  
  <https://www.a1k.org/forum/index.php?threads/11780/post-334505>
  
  - Post #107, 2011-03-08, quiet power supply: 
  
  <https://www.a1k.org/forum/index.php?threads/11780/post-412297>
  
  - Post #141, 2012-05-27, Indivision AGA MK2 and fan: 
  
  <https://www.a1k.org/forum/index.php?threads/11780/post-521331>
  
  - Post #144, 2012-05-30, yellow expansion-port fan (photo): 
  
  <https://www.a1k.org/forum/index.php?threads/11780/post-522149>
  
  - Post #146, 2012-05-30, description of the holder: 
  
  <https://www.a1k.org/forum/index.php?threads/11780/post-522154>
  
  - Post #148, 2012-06-03, thread closed: 
  
  <https://www.a1k.org/forum/index.php?threads/11780/post-523907>
  
- A1K forum, continuation thread "A4oooD/o6o - 1oo MHz (Ratte)", 

<https://www.a1k.org/forum/index.php?threads/32293/>

  - Post #75, 2016-07-17, conditions for 100 MHz including cooling: 
  
  <https://www.a1k.org/forum/index.php?threads/32293/post-962515>


---

## Notes / Hinweise

**EN:** In the same thread (8 July 2009), the forum user AndreasFFM wrote that he had chosen a slot fan for his own machine, which sucks the warm air out directly below his Voodoo card. This is his solution and not part of my project.

**Safety.** The power supply works with mains voltage (230 V). Please be careful, and open it only if you know what you are doing. As always, I accept no liability for damage.

**DE:** Im selben Thread (8. Juli 2009) schrieb der Forennutzer AndreasFFM, dass er sich für seinen Rechner für einen Slotlüfter entschieden hat, der die warme Luft direkt unter seiner Voodoo-Karte absaugt. Das ist seine Lösung und kein Teil meines Projekts.

**Sicherheit.** Das Netzteil arbeitet mit Netzspannung (230 V). Bitte Vorsicht, und nur öffnen, wenn man weiß, was man tut. Ich übernehme wie immer keine Haftung für Schäden.

---

<sub>Project page last updated / Seite zuletzt aktualisiert: 2026-12-09</sub>
