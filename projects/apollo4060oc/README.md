# Apollo 4060 Overclocking / Stable 68060 operation up to 100 MHz

> **EN:** Overclocking of the Apollo 4060 accelerator in my Amiga 4000: the 68060 runs at up to 100 MHz instead of 50 MHz, while the card's RAM runs at half the CPU clock. Three changes make this possible: a faster oscillator, the CLK jumper in the '040 position and one moved SMD resistor on the back. My card needed the 3.5 V regulator modification for 100 MHz, other cards did not.
>
> **DE:** Übertaktung der Apollo 4060 Turbokarte in meinem Amiga 4000: Die 68060 läuft mit bis zu 100 MHz statt 50 MHz, das RAM der Karte mit dem halben CPU-Takt. Drei Änderungen machen das möglich: ein schnellerer Oszillator, der CLK-Jumper in Stellung '040 und ein umgesetzter SMD-Widerstand auf der Rückseite. Meine Karte brauchte für 100 MHz den 3,5-V-Regulator-Mod, andere Karten nicht.

## Release Information / Eckdaten

| | |
|---|---|
| **Project start / Projektbeginn** | 2011-02 |
| **First release / Erste Veröffentlichung** | 2012-06-03 (A1K forum: showcase thread with the 100 MHz configuration / Showroom-Thread mit der 100-MHz-Konfiguration) |
| **Latest version / Aktuelle Version** | – |
| **Platform / Plattform** | Amiga 4000 with Apollo 4060 (68060) / Amiga 4000 mit Apollo 4060 (68060) |
| **Type / Art** | Hardware (modification / Umbau) |
| **Status** | Completed / Abgeschlossen |
| **Distribution / Verbreitung** | A1K forum thread; no download / A1K-Forenthread; kein Download |
| **License / Lizenz** | None needed: anyone can rebuild it / Keine nötig: Jeder kann es nachbauen |
| **Related projects / Verwandte Projekte** | [Apollo Voltage Regulator](../apollovoltageregulator/) · [Apollo Fix](../apollofix/) · [Thermal Mod](../thermalmod/) |

<!-- TODO Übersicht (projects/README.md): Projektbeginn von 2012-06 auf 2011-02 ändern (vom Autor bestätigt). -->
<!-- TODO Timeline (timeline/README.md): Einträge siehe Rückmeldung. -->

---

## English

### Overview

The Apollo 4060 is an accelerator board for the Amiga 3000 and 4000 with a 68060 processor. As delivered, the processor runs at 50 MHz. In my Amiga 4000 I run it at up to 100 MHz. For this, the CPU clock is raised and the RAM of the card is decoupled from it: at 100 MHz CPU clock the RAM runs at 50 MHz.

I started the experiments in early 2011. 90 MHz were stable in March 2011, and in June 2012 I presented the machine with 100 MHz in the A1K forum. After changes on my mainboard in 2016 (new bus drivers), 100 MHz gave timing problems, and the machine now runs stably at 90 MHz. Other members rebuilt their Apollo 4060 to 100 MHz as well, some of them with the original 3.3 V supply and without the 3.5 V modification.

### Why it was made

I wanted the fastest possible 68060 in my Amiga 4000. The 68060 Rev. 6 can often do more than 50 MHz, and the Apollo 4060 has a footprint for an oscillator with up to 100 MHz. The question was how far my card, my CPU and my mainboard would go, and what each part has to deliver. The result is not a promise for every Apollo, it is what my machine does.

The overclocking belongs to my other Apollo projects: [Apollo Voltage Regulator](../apollovoltageregulator/) raises the supply voltage of the 68060, [Apollo Fix](../apollofix/) makes the system more stable, and [Thermal Mod](../thermalmod/) takes care of the heat. They all serve stable operation of the Apollo beyond its specifications.

### Background

The Apollo 4060 does not divide the clock of the CPU. The 68060 normally runs at the bus clock of 50 MHz, set by a 50 MHz oscillator. When the clock is raised, the RAM would be raised with it, and the RAM is the main limit. The known overclocking method for the Apollo 4060, described in a guide by Daniele Gratteri from 2005, therefore decouples the RAM from the CPU clock. According to the guide, it should be the same change that the manufacturer ACT made at the factory for the 66 MHz boards. The guide also says that the board accepts a clock between 50 and 100 MHz (the silkscreen under the oscillator shows it), and that a Rev. 6 CPU with the mask set E41J should be able to do it. Gratteri tried an 80 MHz and a 100 MHz oscillator, and noticed that the three MACH chips got a little warmer. He thought that cooling them might give the board more stability and a longer life. I followed that guide and the other instructions that were available at the time.

The result depends on many parts. A 68060 of revision 6 is needed, and its limit varies from chip to chip. According to the report on amiga-news.de, I wrote that revision 6 CPUs vary between about 90 and 115 MHz. Beyond the CPU, the RAM, the MACH chips and the mainboard also decide. This is why the same modification gives different results on different machines. A Czech collection of test notes (3dgrafika) points the same way. In my reading of the Czech text, it notes a Rev. 6 CPU that reached 80 MHz on an Apollo 4060 and on an Apollo 1260, but failed at 100 MHz even with 3.5 V.

### Project History

Before the Apollo 4060, my Amiga 4000 had a Blizzard 4030 with 50 MHz. Then I changed to an Apollo 4060 that forum member MastaTabs offered me. The exact date of the change cannot be proven any more. The Apollo 4060 was there at the latest in February 2011.

**Early 2011.** With the original 3.3 V supply, the overclocked CPU reached its limit at 80 MHz. In February 2011 I began to raise the supply voltage of the regulator, see [Apollo Voltage Regulator](../apollovoltageregulator/). With 3.5 V, 90 MHz and 100 MHz also worked in my tests.

**March 2011.** On 8 March 2011 I wrote in the showcase thread of my Amiga 4000 that the machine now started with the 68060 at 100 MHz, and that a long stress test would follow. On 16 March 2011 I reported that it ran stably at 90 MHz. SysSpeed 2.6 showed 119.25 MIPS and 47.70 MFLOPS. amiga-news.de reported the 90 MHz.

**May 2012.** On 27 May 2012 I wrote that I wanted to raise the Apollo 4060 from 90 to 100 MHz again, a second attempt.

**June 2012.** On 3 June 2012 I opened a new showcase thread, "A4oooD/o6o - 1oo MHz", for the Amiga 4000 with the 68060 at 100 MHz. The specification in the first post: Apollo 4060/060 with the 3.5 V regulator modification, MC68060 Rev. 6 at 100 MHz, 128 MB RAM on the Apollo, 256 MB ZorRAM and 16 MB onboard RAM at 60 ns. On 4 June 2012 amiga-news.de reported it and linked the overclocking guides for the Apollo 4060 and the Apollo 1260. On 5 June 2012 a forum member congratulated me on the stable 100 MHz. On 7 June 2012 I posted a P96Speed benchmark with five CPU configurations (see Technical Description).

**May 2016.** A forum member asked how stable 100 MHz had proven to be after long use. In my answer I said that bus drivers had to be replaced on my mainboard, and that 100 MHz then gave timing problems. So it also depends on the computer. I use the card with 90 MHz now. I do not use SCSI on the card, I prefer IDE.

**July 2016.** On 17 July 2016 I listed what a card needs for 100 MHz (see Technical Description). The same day Lemmy wrote that he had rebuilt his Apollo to 100 MHz following my specifications. He had experimented with more voltage from a modified regulator, but did not need it. For stable operation, the cooling of the MACH chips had been much more important for him. He would not run it in a desktop case, because of heat build-up and noise.

**August 2016.** Taschenlampe tried the modification on his Apollo 4060. After moving the resistor and the jumper, the card first stayed silent. The oscillator was the solution: on 10 August 2016 he reported that the card worked at 66 MHz with RAM at half clock. He thanked me for the tips and wrote on 13 August 2016 that he would test 100 MHz with 3.3 V. milo wrote on 17 August 2016 that his Apollo 4060 did not work with a 100 MHz oscillator at 3.3 V, so he believed that 3.5 V were needed, together with a Rev. 6 CPU, and that the Apollo is picky about RAM and oscillator. On 26 August 2016 Taschenlampe reported 100 MHz with the default core voltage of 3.3 V, and embedder welcomed him into the "100 MHz club". On 28 August 2016 it was noted in the thread that three members had their Apollo 4060 running at 100 MHz: me, Lemmy and Taschenlampe.

### Technical Description

The overclocking needs three changes on the Apollo 4060:

1. **Oscillator.** The oscillator is replaced by one for the higher CPU clock. For my tests I had an 80 MHz and a 100 MHz crystal oscillator. The 90 MHz version was an SMD part on a small perfboard that served as an adapter.
2. **CLK jumper.** The jumper on the top side of the card is moved from the '060 to the '040 position. This looks wrong for a 68060, but it is correct for the overclocking.
3. **SMD resistor.** On the back of the card, at the pads marked CLKEN, an SMD resistor is moved from the GND pad to the CLK pad (shown in Gratteri's drawing). This sets the RAM to half of the CPU clock. At 50 MHz CPU clock the RAM then runs at 25 MHz, at 100 MHz at 50 MHz.

The instructions I followed are in the guide by Gratteri (see Hardware Documentation). The 3.5 V regulator modification is described on its own page: [Apollo Voltage Regulator](../apollovoltageregulator/).

**What a card needs for 100 MHz.** On 17 July 2016, I listed these conditions for my Apollo 4060: good RAM (60 ns or even 50 ns), a 68060 of the last mask, a tolerant computer (on my mainboard I got timing problems after the bus drivers were replaced), MACH chips of the right type, the modified voltage regulator, and cooling "for the conscience". The cooling is described in [Thermal Mod](../thermalmod/): active cooler on the 68060 and passive heatsinks on the three MACH chips.

**Why 3.5 V on my card, but not on others.** On my card, 100 MHz needed the 3.5 V regulator modification. Other members reached 100 MHz with the original 3.3 V. In my view, this comes from component tolerances of the CPU, the mainboard and the accelerator card, which add up differently in every machine.

**RAM.** The card also supports ED memory, an EDO module with SRAM as a buffer. At the time, it was only available in the server area, and 4 x 32 MB were not affordable, so I did not use it. The technology behind it is still interesting to me.

**Measurements.**

| Date | Clock | Test | Result |
|---|---|---|---|
| 2011-03-16 | 90 MHz | SysSpeed 2.6 | 119.25 MIPS, 47.70 MFLOPS |
| 2012-06-07 | 66, 80 and 100 MHz | P96Speed, five CPU configurations (ECo030/25, Blizzard 4030/50 and the Apollo 4060 with 66, 80 and 100 MHz), 640x480 8 bit (13 s) and 1280x1024 32 bit (30 s), with the experimental OpenPCI Radeon driver | see the attachment in the forum thread |

I confirmed the configuration as stable in practical operation. I no longer have the exact length of the stress test or a list of all stability tests.
<!-- TODO: P96Speed-Ergebnisse (Post #27) als Screenshot nachreichen, Ablage in images/; Autor reicht sie nach. -->

### Features

- 68060 at up to 100 MHz instead of 50 MHz (90 MHz stable today)
- RAM at half the CPU clock (100 MHz CPU, 50 MHz RAM)
- Three changes on the card: oscillator, CLK jumper, one SMD resistor
- Combined with the 3.5 V regulator modification and the cooling from Thermal Mod
- Documented by SysSpeed and P96Speed benchmarks
- Rebuilt by other members, partly without the voltage modification

### Requirements

- Amiga 3000 or 4000 with an Apollo 4060 and a 68060 of Rev. 6
- Good RAM (60 ns, better 50 ns) in the card
- MACH chips of the right type
- A tolerant mainboard
- Soldering skills; for my card also the 3.5 V regulator modification
- Cooling, see [Thermal Mod](../thermalmod/)

### Known Limitations

- Not every Apollo 4060 can be clocked to 100 MHz. The CPU, the RAM, the MACH chips and the mainboard decide.
- On my mainboard, 100 MHz gave timing problems after the bus drivers had been replaced. The machine runs at 90 MHz today.
- The RAM runs at half the CPU clock, so the RAM speed does not rise with the CPU.
- I do not use SCSI on the card.
- The exact length of the stress test and the type of the MACH chips and of the RAM are not documented. I also do not know whether I replaced the SMD electrolytic capacitors.
- Overclocking goes beyond the specification of the parts, and heat and noise rise with it (see Lemmy's remark about the desktop case).

### Version History

| Version | Date | Notes |
|---------|------|-------|
| – | Early 2011 | With 3.3 V, 80 MHz were the limit. With 3.5 V, 90 and 100 MHz also worked |
| – | 2011-03-16 | 90 MHz stable, with the 90 MHz oscillator as an SMD part on a perfboard adapter (first 100 MHz start on 2011-03-08) |
| – | 2012-06-03 | 100 MHz presented in a new showcase thread |
| – | 2016-05 | After replacing bus drivers on the mainboard: timing problems at 100 MHz, back to 90 MHz |

---

## Deutsch

### Übersicht

Die Apollo 4060 ist eine Beschleunigerkarte für den Amiga 3000 und 4000 mit 68060-Prozessor. Im Auslieferungszustand läuft der Prozessor mit 50 MHz. In meinem Amiga 4000 betreibe ich ihn mit bis zu 100 MHz. Dafür wird der CPU-Takt erhöht und das RAM der Karte davon abgekoppelt: Bei 100 MHz CPU-Takt läuft das RAM mit 50 MHz.

Die Versuche habe ich Anfang 2011 begonnen. Im März 2011 liefen 90 MHz stabil, und im Juni 2012 habe ich den Rechner mit 100 MHz im A1K-Forum vorgestellt. Nach Änderungen an meinem Mainboard 2016 (neue Bustreiber) gab es bei 100 MHz Timingprobleme, und der Rechner läuft jetzt stabil mit 90 MHz. Auch andere Mitglieder haben ihre Apollo 4060 auf 100 MHz umgebaut, einige davon mit der originalen 3,3-V-Versorgung und ohne den 3,5-V-Mod.

### Warum es entstand

Ich wollte die schnellste mögliche 68060 in meinem Amiga 4000. Die 68060 Rev. 6 schafft oft mehr als 50 MHz, und die Apollo 4060 hat einen Platz für einen Oszillator mit bis zu 100 MHz. Die Frage war, wie weit meine Karte, meine CPU und mein Mainboard gehen und was jedes Teil dafür leisten muss. Das Ergebnis ist kein Versprechen für jede Apollo, es ist das, was mein Rechner macht.

Die Übertaktung gehört zu meinen anderen Apollo-Projekten: [Apollo Voltage Regulator](../apollovoltageregulator/) hebt die Versorgungsspannung der 68060, [Apollo Fix](../apollofix/) macht das System stabiler, und [Thermal Mod](../thermalmod/) kümmert sich um die Wärme. Sie dienen alle dem stabilen Betrieb der Apollo über ihre Spezifikationen hinaus.

### Hintergrund

Die Apollo 4060 teilt den Takt der CPU nicht. Die 68060 läuft normalerweise mit dem Bustakt von 50 MHz, vorgegeben durch einen 50-MHz-Oszillator. Wird der Takt erhöht, würde das RAM mitgehen, und das RAM ist die wichtigste Grenze. Die bekannte Übertaktungsmethode für die Apollo 4060, beschrieben in einer Anleitung von Daniele Gratteri von 2005, koppelt das RAM deshalb vom CPU-Takt ab. Laut der Anleitung soll es dieselbe Änderung sein, die der Hersteller ACT ab Werk bei den 66-MHz-Karten gemacht hat. Die Anleitung sagt auch, dass die Karte einen Takt zwischen 50 und 100 MHz akzeptiert (der Siebdruck unter dem Oszillator zeigt es) und dass eine CPU der Rev. 6 mit dem Mask Set E41J das schaffen sollte. Gratteri probierte einen 80-MHz- und einen 100-MHz-Oszillator aus und bemerkte, dass die drei MACH-Chips etwas wärmer wurden. Er meinte, ihre Kühlung könne der Karte mehr Stabilität und eine längere Lebensdauer geben. Ich habe diese Anleitung und die anderen damals verfügbaren Anleitungen befolgt.

Das Ergebnis hängt von vielen Teilen ab. Nötig ist eine 68060 der Revision 6, deren Grenze von Chip zu Chip schwankt. Laut der Meldung auf amiga-news.de habe ich geschrieben, dass Rev.-6-CPUs zwischen etwa 90 und 115 MHz streuen. Neben der CPU entscheiden auch das RAM, die MACH-Chips und das Mainboard. Deshalb bringt dieselbe Änderung auf verschiedenen Rechnern unterschiedliche Ergebnisse. Eine tschechische Sammlung von Testnotizen (3dgrafika) weist in dieselbe Richtung. Nach meiner Lesart des tschechischen Textes nennt sie eine Rev.-6-CPU, die auf einer Apollo 4060 und einer Apollo 1260 80 MHz erreichte, bei 100 MHz aber selbst mit 3,5 V ausfiel.

### Projektgeschichte

Vor der Apollo 4060 hatte mein Amiga 4000 eine Blizzard 4030 mit 50 MHz. Dann bin ich auf eine Apollo 4060 gewechselt, die mir das Forenmitglied MastaTabs angeboten hat. Das genaue Datum des Wechsels lässt sich nicht mehr belegen. Die Apollo 4060 war spätestens im Februar 2011 da.

**Anfang 2011.** Mit der originalen 3,3-V-Versorgung war bei der übertakteten CPU bei 80 MHz Schluss. Im Februar 2011 habe ich begonnen, die Versorgungsspannung des Reglers zu erhöhen, siehe [Apollo Voltage Regulator](../apollovoltageregulator/). Mit 3,5 V gingen in meinen Tests auch 90 MHz und 100 MHz.

**März 2011.** Am 8. März 2011 schrieb ich im Showroom-Thread meines Amiga 4000, dass der Rechner jetzt mit der 68060 bei 100 MHz startet und ein langer Stresstest folgt. Am 16. März 2011 berichtete ich, dass er stabil mit 90 MHz läuft. SysSpeed 2.6 zeigte 119,25 MIPS und 47,70 MFLOPS. amiga-news.de meldete die 90 MHz.

**Mai 2012.** Am 27. Mai 2012 schrieb ich, dass ich die Apollo 4060 noch einmal von 90 auf 100 MHz anheben wollte, der zweite Versuch.

**Juni 2012.** Am 3. Juni 2012 habe ich für den Amiga 4000 mit der 68060 bei 100 MHz einen neuen Showroom-Thread eröffnet, „A4oooD/o6o - 1oo MHz“. Die Ausstattung im ersten Beitrag: Apollo 4060/060 mit dem 3,5-V-Regulator-Mod, MC68060 Rev. 6 mit 100 MHz, 128 MB RAM auf der Apollo, 256 MB ZorRAM und 16 MB Onboard-RAM mit 60 ns. Am 4. Juni 2012 meldete amiga-news.de das und verlinkte die Übertaktungsanleitungen für die Apollo 4060 und die Apollo 1260. Am 5. Juni 2012 gratulierte ein Forenmitglied zu den stabilen 100 MHz. Am 7. Juni 2012 postete ich einen P96Speed-Benchmark mit fünf CPU-Konfigurationen (siehe Technische Beschreibung).

**Mai 2016.** Ein Forenmitglied fragte, wie stabil sich die 100 MHz nach langer Nutzung erwiesen haben. In meiner Antwort sagte ich, dass auf meinem Mainboard Bustreiber getauscht werden mussten und es danach bei 100 MHz Timingprobleme gab. Es hängt also auch vom Rechner ab. Ich betreibe die Karte jetzt mit 90 MHz. SCSI nutze ich bei der Karte nicht, mit IDE bin ich glücklicher.

**Juli 2016.** Am 17. Juli 2016 habe ich aufgelistet, was eine Karte für 100 MHz braucht (siehe Technische Beschreibung). Am selben Tag schrieb Lemmy, dass er seine Apollo nach meinen Vorgaben auf 100 MHz umgebaut hat. Mit mehr Spannung über einen modifizierten Regler hatte er experimentiert, brauchte sie aber nicht. Für den stabilen Betrieb war bei ihm die Kühlung der MACH-Chips viel wichtiger. Im Desktopgehäuse würde er es nicht betreiben, wegen Hitzestau und Lärm.

**August 2016.** Taschenlampe probierte den Umbau an seiner Apollo 4060 aus. Nach dem Umsetzen von Widerstand und Jumper blieb die Karte zuerst stumm. Die Lösung war der Oszillator: Am 10. August 2016 berichtete er, dass die Karte mit 66 MHz bei halbem RAM-Takt läuft. Er bedankte sich für die Tipps und schrieb am 13. August 2016, dass er 100 MHz mit 3,3 V testen wolle. milo schrieb am 17. August 2016, dass seine Apollo 4060 mit einem 100-MHz-Oszillator bei 3,3 V nicht lief, er also die 3,5 V für nötig hielt, dazu eine Rev.-6-CPU, und dass die Apollo bei RAM und Oszillator wählerisch ist. Am 26. August 2016 meldete Taschenlampe 100 MHz mit der Standard-Kernspannung von 3,3 V, und embedder begrüßte ihn im „100-MHz-Club“. Am 28. August 2016 wurde im Thread festgehalten, dass drei Mitglieder die Apollo 4060 auf 100 MHz laufen haben: ich, Lemmy und Taschenlampe.

### Technische Beschreibung

Die Übertaktung braucht drei Änderungen an der Apollo 4060:

1. **Oszillator.** Der Oszillator wird gegen einen für den höheren CPU-Takt ersetzt. Für meine Tests hatte ich einen 80-MHz- und einen 100-MHz-Quarzoszillator. Die 90-MHz-Version war ein SMD-Bauteil auf einer kleinen Lochrasterplatine, die als Adapter diente.
2. **CLK-Jumper.** Der Jumper auf der Oberseite der Karte wird von '060 auf '040 gesteckt. Das sieht für eine 68060 falsch aus, ist für die Übertaktung aber richtig.
3. **SMD-Widerstand.** Auf der Rückseite der Karte wird an den mit CLKEN beschrifteten Pads ein SMD-Widerstand vom GND-Pad auf das CLK-Pad umgesetzt (zu sehen in Gratteris Zeichnung). Das stellt das RAM auf die Hälfte des CPU-Takts. Bei 50 MHz CPU-Takt läuft das RAM dann mit 25 MHz, bei 100 MHz mit 50 MHz.

Die Anleitung, nach der ich gearbeitet habe, steht bei Gratteri (siehe Hardware-Dokumentation). Der 3,5-V-Regulator-Mod ist auf einer eigenen Seite beschrieben: [Apollo Voltage Regulator](../apollovoltageregulator/).

**Was eine Karte für 100 MHz braucht.** Am 17. Juli 2016 habe ich diese Bedingungen für meine Apollo 4060 aufgelistet: gutes RAM (60 ns oder sogar 50 ns), eine 68060 der letzten Maske, ein toleranter Rechner (auf meinem Mainboard gab es Timingprobleme, nachdem die Bustreiber getauscht wurden), MACH-Chips vom richtigen Typ, der modifizierte Spannungsregler und Kühlung „fürs Gewissen“. Die Kühlung steht in [Thermal Mod](../thermalmod/): aktiver Kühler auf der 68060 und passive Kühlrippen auf den drei MACH-Chips.

**Warum 3,5 V bei meiner Karte, aber nicht bei anderen.** Bei meiner Karte brauchten 100 MHz den 3,5-V-Regulator-Mod. Andere Mitglieder erreichten 100 MHz mit den originalen 3,3 V. Nach meiner Einschätzung liegt das an Bauteiltoleranzen von CPU, Mainboard und Turbokarte, die sich in jedem Rechner anders aufaddieren.

**RAM.** Die Karte unterstützt auch ED-Speicher, ein EDO-Modul mit SRAM als Puffer. Den gab es damals nur im Serverbereich, und 4 x 32 MB waren nicht wirklich finanzierbar, also habe ich ihn nicht genutzt. Die Technik dahinter finde ich bis heute interessant.

**Messungen.**

| Datum | Takt | Test | Ergebnis |
|---|---|---|---|
| 2011-03-16 | 90 MHz | SysSpeed 2.6 | 119,25 MIPS, 47,70 MFLOPS |
| 2012-06-07 | 66, 80 und 100 MHz | P96Speed, fünf CPU-Konfigurationen (ECo030/25, Blizzard 4030/50 und die Apollo 4060 mit 66, 80 und 100 MHz), 640x480 8 Bit (13 s) und 1280x1024 32 Bit (30 s), mit dem experimentellen OpenPCI-Radeon-Treiber | siehe Anhang im Forenthread |

Die Konfiguration habe ich im praktischen Betrieb als stabil bestätigt. Die genaue Dauer des Stresstests und eine Liste aller Stabilitätstests habe ich nicht mehr.
<!-- TODO: P96Speed-Ergebnisse (Post #27) als Screenshot nachreichen, Ablage in images/; Autor reicht sie nach. -->

### Funktionen

- 68060 mit bis zu 100 MHz statt 50 MHz (heute stabil mit 90 MHz)
- RAM mit dem halben CPU-Takt (100 MHz CPU, 50 MHz RAM)
- Drei Änderungen an der Karte: Oszillator, CLK-Jumper, ein SMD-Widerstand
- Kombiniert mit dem 3,5-V-Regulator-Mod und der Kühlung aus Thermal Mod
- Mit SysSpeed- und P96Speed-Benchmarks dokumentiert
- Von anderen Mitgliedern nachgebaut, teils ohne den Spannungs-Mod

### Voraussetzungen

- Amiga 3000 oder 4000 mit Apollo 4060 und einer 68060 der Rev. 6
- Gutes RAM (60 ns, besser 50 ns) in der Karte
- MACH-Chips vom richtigen Typ
- Ein tolerantes Mainboard
- Lötkenntnisse; bei meiner Karte auch der 3,5-V-Regulator-Mod
- Kühlung, siehe [Thermal Mod](../thermalmod/)

### Bekannte Einschränkungen

- Nicht jede Apollo 4060 lässt sich auf 100 MHz takten. CPU, RAM, MACH-Chips und Mainboard entscheiden.
- Auf meinem Mainboard gab es bei 100 MHz Timingprobleme, nachdem die Bustreiber getauscht wurden. Der Rechner läuft heute mit 90 MHz.
- Das RAM läuft mit dem halben CPU-Takt, die RAM-Geschwindigkeit steigt also nicht mit der CPU.
- SCSI nutze ich bei der Karte nicht.
- Die genaue Dauer des Stresstests sowie der Typ der MACH-Chips und des RAMs sind nicht dokumentiert. Ob ich die SMD-Elkos getauscht habe, weiß ich auch nicht.
- Übertakten geht über die Spezifikation der Teile hinaus, und Wärme und Lärm steigen mit (siehe Lemmys Bemerkung zum Desktopgehäuse).

### Versionsgeschichte

| Version | Datum | Beschreibung |
|---------|-------|--------------|
| – | Anfang 2011 | Mit 3,3 V war bei 80 MHz Schluss. Mit 3,5 V gingen auch 90 und 100 MHz |
| – | 2011-03-16 | 90 MHz stabil, mit dem 90-MHz-Oszillator als SMD-Bauteil auf einem Lochrasteradapter (erster 100-MHz-Start am 2011-03-08) |
| – | 2012-06-03 | 100 MHz in einem neuen Showroom-Thread vorgestellt |
| – | 2016-05 | Nach dem Tausch der Bustreiber auf dem Mainboard: Timingprobleme bei 100 MHz, zurück auf 90 MHz |

---

## Hardware Documentation / Hardware-Dokumentation

| Item / Inhalt | Link |
|---|---|
| Overclocking guide for the Apollo 4060 / Übertaktungsanleitung für die Apollo 4060 (Daniele Gratteri, 2005, historical reference / historische Referenz; original offline, archive copy / Original offline, Archivkopie) | <https://web.archive.org/web/20180326172742/http://www.webalice.it/gratteri/apollooverclock.html> |
| Overclocking test notes for turbo cards (Apollo 4060 and 1260, Cyberstorm MK II), in Czech / Übertaktungs-Testnotizen für Turbokarten (Apollo 4060 und 1260, Cyberstorm MK II), auf Tschechisch (3dgrafika, archive copy / Archivkopie) | <https://web.archive.org/web/20120807055533/http://chain.3dgrafika.cz/100mhz/> |
| 3.5 V regulator modification / 3,5-V-Regulator-Mod | [Apollo Voltage Regulator](../apollovoltageregulator/) |
| Photos of oscillator, CLK jumper and SMD resistor / Fotos von Oszillator, CLK-Jumper und SMD-Widerstand | see Gallery / siehe Galerie |

---

## Gallery / Galerie

### Photos / Fotos

<!-- TODO: Der Autor reicht Fotos nach, Ablage in images/. Vorschläge: (1) Oszillator der Apollo 4060, (2) umgesetzter SMD-Widerstand auf der Rückseite, (3) CLK-Jumper auf der Oberseite, (4) Gesamtansicht der Apollo 4060 im A4000, (5) der 90-MHz-Oszillator als SMD-Bauteil auf der Lochrasterplatine. -->

---

## References / Quellen

- A1K forum, showcase thread "A4000D - Blizzard4030 - Cybervision64 4MB (Ratte)":

<https://www.a1k.org/forum/index.php?threads/11780/>

  - Post #107, 2011-03-08, first start with 100 MHz: <https://www.a1k.org/forum/index.php?threads/11780/post-412297>
  - Post #110, 2011-03-16, stable at 90 MHz, SysSpeed: <https://www.a1k.org/forum/index.php?threads/11780/post-413728>
  - Post #141, 2012-05-27, second attempt with 100 MHz: <https://www.a1k.org/forum/index.php?threads/11780/post-521331>

- A1K forum, showcase thread "A4oooD/o6o - 1oo MHz (Ratte)":

<https://www.a1k.org/forum/index.php?threads/32293/>

  - Post #1, 2012-06-03, specification with 100 MHz: <https://www.a1k.org/forum/index.php?threads/32293/post-523904>
  - Post #19, 2012-06-05, congratulations: <https://www.a1k.org/forum/index.php?threads/32293/post-524688>
  - Post #27, 2012-06-07, P96Speed benchmark: <https://www.a1k.org/forum/index.php?threads/32293/post-525164>
  - Post #67, 2016-05-04, bus drivers and 90 MHz: <https://www.a1k.org/forum/index.php?threads/32293/post-941286>
  - Post #75, 2016-07-17, conditions for 100 MHz: <https://www.a1k.org/forum/index.php?threads/32293/post-962515>
  - Post #76, 2016-07-17, Lemmy: <https://www.a1k.org/forum/index.php?threads/32293/post-962539>
  - Post #80, 2016-08-10, Taschenlampe, oscillator: <https://www.a1k.org/forum/index.php?threads/32293/post-968838>
  - Post #92, 2016-08-17, milo: <https://www.a1k.org/forum/index.php?threads/32293/post-971044>
  - Post #96, 2016-08-26, Taschenlampe at 100 MHz with 3.3 V (welcome by embedder in post #99): <https://www.a1k.org/forum/index.php?threads/32293/post-973572>
  - Post #107, 2016-08-28, three members at 100 MHz: <https://www.a1k.org/forum/index.php?threads/32293/post-974065>

- amiga-news.de, 2012-06-04, "Pictures: Amiga 4000/060 with 100 MHz":

<https://amiga-news.de/en/news/AN-2012-06-00016-EN.html>

- Daniele Gratteri, "Overclock della Apollo 4060 Turbo" (2005-09-18), archive copy of 2018-03-26:

<https://web.archive.org/web/20180326172742/http://www.webalice.it/gratteri/apollooverclock.html>

- 3dgrafika, "100 MHz Project" (Czech), archive copy of 2012-08-07:

<https://web.archive.org/web/20120807055533/http://chain.3dgrafika.cz/100mhz/>

<!-- TODO: Die amiga-news-Meldung von 2011-03 (90 MHz) konnte nicht geöffnet werden (https://amiga-news.de/en/news/AN-2011-03-00035-EN.html, Fehler beim Abruf). Bei Bedarf als Quelle ergänzen, sobald geprüft. -->

---

## Notes / Hinweise

**EN:** Thanks to Daniele Gratteri for the overclocking guide, to MastaTabs for the Apollo 4060, to Lemmy and Taschenlampe for rebuilding their cards and sharing the results, to milo for his experience with a 100 MHz oscillator at 3.3 V, and to dayowalker for the question that made me write down the conditions for 100 MHz. Overclocking goes beyond the specification of the parts. As always, I accept no liability for damage.

**DE:** Dank an Daniele Gratteri für die Übertaktungsanleitung, an MastaTabs für die Apollo 4060, an Lemmy und Taschenlampe für den Umbau ihrer Karten und die Ergebnisse an milo für seine Erfahrung mit einem 100-MHz-Oszillator bei 3,3 V sowie an dayowalker für die Frage, die mich die Bedingungen für 100 MHz hat aufschreiben lassen. Übertakten geht über die Spezifikation der Teile hinaus. Ich übernehme wie immer keine Haftung für Schäden.

---

<sub>Project page last updated / Seite zuletzt aktualisiert: 2026-12-12</sub>
