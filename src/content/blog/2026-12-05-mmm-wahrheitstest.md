---
title: "Der MMM-Wahrheitstest: Ich habe die Wahrheit erfunden, um ein Marketing Mix Modell zu prüfen"
description: "Findet ein Marketing Mix Modell die Wirkung jedes Werbekanals, wenn man die Wahrheit kennt? Ich habe Daten nach einer bekannten Formel erzeugt und 40 Mal pro Budgetplan nachgerechnet. Mit gleichbleibenden Budgets liegt das Modell im Schnitt 543 % daneben, bei einem R² von 0.86. Mit einer einzigen Pause von vier Wochen pro Kanal und Jahr sind es 45 %. Mit Code, Live-Seite und einem Kapitel für kleine Budgets."
pubDate: 2026-12-05
readTime: 9
category: "Machine Learning"
tags: ["Marketing Mix Modeling", "MMM", "Simulation", "Attribution", "Media", "Experimente", "Python", "Open Source"]
cover: "../../assets/blog/mmm-wahrheitstest-cover.png"
hideCover: true
---

**Stand:** Dezember 2026 · **Autor:** Thomas Ebermann · **Lesedauer:** ca. 9 Minuten

Marketing Mix Models sind gerade wieder überall. Google hat mit [Meridian](https://developers.google.com/meridian/docs/basics/about-the-project)
ein eigenes Open-Source-MMM, Meta hat Robyn, und auf LinkedIn wird alle zwei Wochen eine neue Sau durchs Dorf
gejagt, die verspricht, endlich zu zeigen, welcher Werbefranken wirkt. Ich habe in den letzten Jahren selber
einige dieser Modelle gebaut und präsentiert. Und lustigerweise stellt in der Präsentation fast nie jemand die
eine Frage, die eigentlich zählt: Stimmt das, was das Modell sagt?

Früher habe ich die Antwort auf diese Frage im R² gesucht. Hohes R², Modell passt, Präsentation fertig. Heute
halte ich das für ziemlich naiv, und zwar weil man in der echten Welt die Wahrheit nie kennt. Man kann ein Modell
also gar nicht an der Wahrheit messen, sondern nur daran, wie gut es die Vergangenheit nachzeichnet.

Ausser man erfindet die Wahrheit selbst. Genau das habe ich gemacht. Alles ist offen:
[die Live-Seite mit allen Grafiken](https://plotti.github.io/mmm-wahrheitstest/) und der
[Code auf GitHub](https://github.com/plotti/mmm-wahrheitstest), ein Befehl rechnet alle Zahlen in einer halben
Minute neu.

![Hero der Live-Seite: 40 Modellläufe je Budgetplan, die Abweichung der geschätzten Rendite vom wahren Wert](../../assets/blog/mmm-wahrheitstest-hero.png)

## Wie testet man ein Modell, wenn man die Wahrheit kennt?

Die Idee ist simpel. Ich erzeuge drei Jahre Wochendaten nach einer festen Formel: eine Marke mit 650 Downloads
pro Woche, die ohne Werbung kommen, eine Saison, die im Winter etwas mehr bringt, fünf Werbekanäle mit bekannter
Nachwirkung und Sättigung, und ein bisschen Zufall obendrauf.

```
Downloads = 650 + 90 · Saison + Σ Maximalwirkung · Sättigung(Nachwirkung(Spend)) + Zufall
```

TV und OOH laufen in Flights, also ein paar Monate an, dann wieder aus. Social, SEA und Display laufen immer.
Das ist im Grunde der Mediaplan, den ich in Firmen am häufigsten sehe. Dann gebe ich die Daten einem ganz normalen
MMM: Nachwirkung als geometrischer Adstock, Sättigung als Logarithmus, geschätzt bayesianisch, wie es auch
Googles Meridian tut. Das heisst, das Modell startet mit einer Vorstellung pro Kanal (dem Prior), schaut, wie gut
jede mögliche Wirkung zu den Daten passt, und landet bei einer Posterior: einer Schätzung mit eingebauter
Unsicherheit. Die Priors sind breit und um null zentriert, ich verrate dem Modell also nichts. Es kennt die Formel
nicht und setzt die Nachwirkung so an, wie eine Analystin das ohne Vorwissen tun würde. Am Schluss vergleiche ich,
was das Modell über jeden Kanal sagt, mit dem, was ich hineingesteckt habe.

Das Schöne an der bayesianischen Variante: Man sieht direkt, wie sicher sich das Modell ist. Hier ein einzelner
Durchlauf, die Posterior pro Kanal für die drei Budgetpläne, der senkrechte Strich ist die Wahrheit. Bei
gleichbleibenden Budgets liegt die graue Kurve fast flach am Boden: Das Modell weiss es schlicht nicht.

![Posterior der Rendite je Kanal und Budgetplan in einem Durchlauf, senkrechter Strich = Wahrheit](../../assets/blog/mmm-wahrheitstest-posterior.png)

Das Jahresbudget bleibt dabei immer gleich. Es ändert sich nur der Takt: gleichbleibend, zufällig um ±20 %
verschoben, gegenläufig verschoben, oder mit kurzen, geplanten Pausen. Jeder Plan läuft 40 Mal mit neuem Zufall.
Das heisst, eine einzelne glückliche Simulation kann das Ergebnis nicht tragen.

## Was passiert mit gleichbleibenden Budgets?

Das Modell erklärt die Downloads hervorragend. R² von 0.86, die Modellkurve liegt fast perfekt auf der echten.
Und trotzdem liegt die geschätzte Rendite von Social, SEA und Display im Mittel **543 %** neben der Wahrheit.
Das Vorzeichen stimmt in 56 % der Fälle, also kaum besser als eine Münze.

![Links: Ist und Modell bei gleichbleibenden Budgets, fast perfekter Fit. Rechts: wahre Rendite (Raute) gegen Schätzung (Punkt) pro Kanal](../../assets/blog/mmm-wahrheitstest-problem.png)

Wo liegt also das Problem? Ein Kanal, der jede Woche mit demselben Budget läuft, ist für ein Modell nicht vom
Grundrauschen zu unterscheiden. Es sieht nie eine Woche ohne Social, also weiss es nicht, was ohne Social
passieren würde. Das ist die alte Geschichte vom Betrunkenen, der seine Schlüssel unter der Laterne sucht, weil
dort Licht ist: Wir rechnen mit den Daten, die wir haben, und die enthalten die Antwort einfach nicht. Kein
Algorithmus, kein Bayes und kein noch so gutes R² ändert daran etwas.

Lustigerweise ist das in der Forschung längst bekannt. Googles eigene MMM-Leute haben in
[Challenges and Opportunities in Media Mix Modeling](https://research.google/pubs/challenges-and-opportunities-in-media-mix-modeling/)
fünf Modelle mit einem R² von 0.98 bis 0.99 gezeigt, die sich bei der Budgetempfehlung um bis zu 50 %
unterscheiden. In der Agenturpräsentation habe ich das trotzdem nie gehört, ich habe es dort ehrlich gesagt auch
selber nicht erzählt.

## Und was hilft?

Variation. Aber nicht irgendeine. Die drei Varianten im Vergleich, je zwei Jahre Daten:

| Budgetplan | typischer Fehler | Vorzeichen richtig | Testkosten |
|---|---|---|---|
| gleichbleibend | 543 % | 56 % | – |
| ±20 % zufällig verschoben | 117 % | 64 % | 0.2 % |
| ±50 % zufällig verschoben | 62 % | 83 % | 1.4 % |
| **4 Wochen Pause pro Kanal und Jahr, versetzt** | **45 %** | **99 %** | **2.2 %** |

Die ±20 %, die man in einem Mediaplan noch gut unterbringt, bringen erstaunlich wenig. Was wirklich wirkt, ist
ein Kanal, der für eine Weile ganz aus ist. Jeder Always-on-Kanal pausiert einmal im Jahr vier Wochen, nie
gleichzeitig mit einem anderen, und das Budget der Pausenwochen fliesst in die übrigen Wochen. Das kostet rund
2 % der Media-Wirkung, weil die anderen Wochen etwas stärker gesättigt sind. Dafür stimmt das Vorzeichen fast
immer.

![Wie oft lag das Modell richtig? Je Strategie 40 Durchläufe, jeder Punkt eine Schätzung pro Kanal: grün nah dran, gelb grob richtig, rot unbrauchbar](../../assets/blog/mmm-wahrheitstest-strip.png)

Eine Falle habe ich dabei selber erst beim Nachrechnen bemerkt: Kanäle „strategisch“ gegeneinander zu
verschieben, also einer hoch, wenn der andere runter geht, klingt clever, ist aber fast so schlecht wie gar
nichts zu ändern. Das Modell kann zwei Kanäle, die sich immer gemeinsam bewegen, nicht auseinanderhalten.

## Wie lang, wie oft?

Die nächste Frage lag auf der Hand: Wären mehr Pausen besser? Oder kürzere?

![Fehler je Pausenlänge und Rhythmus, darunter die Testkosten](../../assets/blog/mmm-wahrheitstest-grid.png)

Die Länge entscheidet, nicht die Häufigkeit. Eine Woche Pause bringt fast nichts (106 % Fehler), weil die
Wirkung der Vorwoche noch nachhallt. Ab drei bis vier Wochen wird es gut, sechs Wochen sind mit 37 % noch etwas
genauer. Zwei Pausen pro Jahr bringen dagegen kaum mehr Genauigkeit als eine, kosten aber doppelt so viel. Und
vier Pausen pro Jahr kippen ins Gegenteil: Jeder Kanal ist dann ein Drittel der Zeit aus, die Pausen folgen dicht
aufeinander, und 17.5 % der Schätzungen sind fälschlich als gesichert ausgewiesen. Das ist der
schlimmste Fall, weil man dann mit Überzeugung das Falsche tut.

Mehr Jahre Daten ersetzen übrigens keine Variation. Mit ±20 % Verschiebungen sinkt der Fehler in vier Jahren nur
auf 67 %. Wer also hofft, das Problem wachse sich mit der Zeit aus, wartet ziemlich lange.

## Wie schnell ist man startklar?

Kaum jemand fängt bei null an. Der realistische Fall: zwei Jahre Daten mit gleichbleibenden Budgets, und ab heute
wird gemessen. Ich habe das Modell nach dem Start alle paar Wochen neu gerechnet.

![Fehler und richtiges Vorzeichen nach dem Start, für drei Programme](../../assets/blog/mmm-wahrheitstest-speed.png)

Ohne Pausen wird es nie gut, der Fehler bleibt bei 600 bis 700 %. Mit Pausen, die übers Jahr verteilt sind,
dauert es rund neun Monate. Am schnellsten geht es mit einem Kickstart: In den ersten 20 Wochen ist jeder Kanal
einmal vier Wochen aus, mit vier Wochen Abstand dazwischen, damit die Nachwirkung abklingen kann. Dann ist das
Modell nach **rund fünf Monaten** gut austariert, mit etwa 50 % Fehler und einem Vorzeichen, das in 91 % der
Fälle stimmt. Der Abstand ist dabei kein Detail: Mit nur zwei Wochen zwischen den Pausen überlagern sich die
Kanäle wieder.

## Was bringt das in Franken?

Ein genaues Modell ist kein Selbstzweck. Die Frage für Entscheider ist: Wenn ich das Budget nach dem Modell
umverteile, was kommt dabei heraus? Auch das lässt sich hier ehrlich nachrechnen. Das Modell verteilt das Budget
nach seinen eigenen Response Curves um, jeder Kanal zwischen 50 % und 200 % seines bisherigen Budgets, und dann
rechnet die echte Formel nach, was diese Umverteilung wirklich bringt.

![ROAS-Veränderung bei gleichem Budget: Modell ohne Pausen, Modell mit Pausen und perfektes Wissen, für drei Ausgangslagen](../../assets/blog/mmm-wahrheitstest-roas.png)

Bei einem typisch verteilten Mix holt das Modell mit Pausen **+9.6 % ROAS** bei gleichem Budget, das sind über
90 % dessen, was mit perfektem Wissen möglich wäre, und es verliert in keinem einzigen Durchlauf Geld. Ein Modell
ohne Pausen verspricht für dieselbe Umverteilung **+296 %**. Tatsächlich bringt es +3.9 %, und in 38 % der Fälle
verliert man Geld. Das ist die Silberkugel in Reinform: Wenn es zu gut klingt, um wahr zu sein, dann ist es das
wahrscheinlich auch nicht. Und ich habe schon selber ganz oft gesehen, wie genau solche Zahlen in einer
Budgetrunde landen.

## Geht das auch mit 40 Franken am Tag?

Das war für mich die spannendste Frage, weil die meisten Firmen in der Schweiz keine fünf Kanäle mit Millionen
haben, sondern Google und Meta mit ein paar Franken am Tag. Ich habe einen Laden simuliert: rund 60 Kunden pro
Tag, Google und Meta mit je CHF 20 pro Tag, die Werbung bringt pro Kanal ein bis zwei Zusatzkunden am Tag, und die
Kunden werden mit 10 % Fehler gezählt. Das Signal ist also winzig.

![Kleine Budgets: der Vier-Wochen-Wechselplan und die Genauigkeit nach 3, 6 und 12 Monaten](../../assets/blog/mmm-wahrheitstest-small.png)

Laufen beide Kanäle immer, findet das Modell auch nach einem Jahr nichts (936 % Fehler). Mit einem
Vier-Wochen-Wechselplan geht es: eine Woche beide an, eine nur Google, eine nur Meta, eine beide aus, und in den
aktiven Wochen das doppelte Tagesbudget. Nach drei Monaten weiss man mit 47 % Fehler, ob sich Werbung überhaupt
lohnt, nach einem Jahr sind es 19 %, und den günstigeren Kanal erkennt das Modell dann in 90 % der Fälle. Wer
lieber nicht verdoppelt und die Pausen einfach als Ersparnis mitnimmt, braucht etwa doppelt so lang. Zufällige
Budgetstufen zwischen 5 und 50 Franken oder „hoch/tief“ statt „an/aus“ sind dagegen ungenauer. Ganz aus schlägt
halb aus.

## Warum keine Geo-Tests?

Die internationale Literatur empfiehlt für genau dieses Problem Geo-Experimente: in einem Teil der Regionen
Werbung an, im anderen aus. In der Schweiz halte ich das für ziemlich schwierig. Wir haben wenige und sehr
unterschiedliche Regionen, TV, Kino und Plakat werden national oder sprachregional gebucht, und Pendler und
Social-Reichweite halten sich nicht an Kantonsgrenzen. Zeitlich versetzte Pausen auf nationaler Ebene brauchen
das alles nicht. Sie sind im Grunde ein Experiment über die Zeit statt über den Raum.

## Die Grenzen

Das ist eine Simulation. Sie zeigt, was ein Modell unter bekannten Bedingungen leisten kann, nicht wie gross die
Werbewirkung in einer bestimmten Firma ist. Wie schnell und wie genau es in der Praxis geht, hängt davon ab, wie
gross die Wirkung im Vergleich zum Rauschen ist. Und auch mit Pausen liegt das Modell im Mittel noch 45 % neben der
Wahrheit, weil seine Sättigungskurve die echte nur annähert. Das ist kein perfektes Messinstrument, aber es ist
der Unterschied zwischen einer Tendenz, auf die man sich verlassen kann, und Rauschen mit Nachkommastellen.

Die grossen Feldexperimente sehen das übrigens genauso: eBay hat Suchanzeigen
[einfach abgeschaltet](https://www.nber.org/papers/w20171), bei den Brand-Keywords ohne kurzfristigen Verlust,
[Facebook hat in 15 Experimenten](https://www.kellogg.northwestern.edu/academics-research/research/detail/2019/a-comparison-of-approaches-to-advertising-measurement-evidence-from/)
gezeigt, wie weit Beobachtungsmethoden danebenliegen, und eine
[Studie über 288 Marken](https://econometricsociety.org/publications/econometrica/2021/07/01/tv-advertising-effectiveness-and-profitability-generalizable)
findet bei vielen TV-Effekten nichts Gesichertes. Mein Wahrheitstest ist im Grunde die kleine, nachrechenbare
Version davon.

## Was nehme ich mit?

1. **Ein hohes R² ist kein Beleg dafür, dass die Wirkung pro Kanal stimmt.** Ohne Variation im Budget rät jedes
   Modell, egal wie gut es die Vergangenheit nachzeichnet.
2. **Vier Wochen Pause pro Kanal und Jahr, versetzt geplant, reichen.** Die Länge zählt, nicht die Häufigkeit,
   und es kostet rund 2 % der Media-Wirkung.
3. **Wer misst, bevor er umverteilt, verdient Geld. Wer umverteilt, ohne zu messen, würfelt.** Beim typischen Mix
   sind das +9.6 % ROAS gegen ein Modell, das +296 % verspricht und in jedem dritten Fall Geld verliert.

Ich würde mein Geld darauf wetten, dass in den nächsten Jahren nicht das beste Modell gewinnt, sondern der
Mediaplan, der dem Modell etwas zu lernen gibt. Das ist unspektakulär, es braucht kein neues Tool, und es kostet
fast nichts. Man muss es nur einplanen, bevor das Kind in den Brunnen gefallen ist.

Wer selber rechnen will: [plotti/mmm-wahrheitstest](https://github.com/plotti/mmm-wahrheitstest), dort lässt sich
jeder eigene Budgetplan in drei Zeilen Python testen. Die
[Live-Seite](https://plotti.github.io/mmm-wahrheitstest/) zeigt alle Grafiken, inklusive eines ROAS-Rechners. Ich
freue mich auf eure Kommentare und Anregungen!
