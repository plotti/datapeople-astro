---
title: "Der vorhergesagte Kundenwert: Warum Werbung und Kundendaten endlich zusammenmüssen"
description: "Werbeplattformen können heute auf den vorhergesagten Kundenwert optimieren, den pLTV. Öffentlich sieht man davon kaum etwas. Der Grund ist selten das Modell, sondern dass Marketing und Kundendaten in zwei Welten leben. Warum das so ist, warum es bei Abos besonders weh tut und wie man die Brücke baut."
pubDate: 2026-12-14
readTime: 10
category: "Marketing"
tags: ["Marketing", "Customer Lifetime Value", "pLTV", "Churn", "First-Party-Daten", "Value-based Bidding", "Data Warehouse"]
cover: "../../assets/blog/vorhergesagter-kundenwert-cover.png"
---

**Stand:** Dezember 2026 · **Autor:** Thomas Ebermann · **Lesedauer:** ca. 10 Minuten

Im [letzten Beitrag](/blog/2026-12-10-vom-cpm-zum-kundenwert/) habe ich dreissig Jahre Werbemetriken durchgegangen, vom ersten Banner 1994 bis zum ROAS. Alle
haben dieselbe Schwäche: Sie hören beim ersten Kontakt auf zu zählen. Ob jemand bleibt, sehen sie nicht. Die
nächste Stufe ist deshalb der **vorhergesagte Kundenwert**, der pLTV (predicted Lifetime Value). Google und Meta
bieten inzwischen an, darauf zu optimieren.

Warum macht das dann kaum jemand? Nun, die kurze Antwort ist: weil Werbung und Kundendaten in zwei Welten leben. Die
längere Antwort ist dieser Beitrag.

## Zwei Welten, die nie miteinander geredet haben

Ich habe auf [beiden Seiten gearbeitet](https://thomas.ebermann.ch/). Als Data Scientist in Medienhäusern hatte ich die Kundendaten: wer ein Abo
abschliesst, wer kündigt, wer jahrelang bleibt. Auf Agenturseite hatte ich die Kampagnendaten: Einblendungen,
Klicks, Kosten pro Anmeldung. Was ich auf keiner der beiden Seiten hatte, war die Verbindung dazwischen.

Und das ist kein Zufall. Marketing und Data Science sitzen in den meisten Unternehmen in verschiedenen Abteilungen,
mit verschiedenen Systemen und verschiedenen Zielen. Ich habe schon selber ganz oft gesehen, dass man versucht, die
Lücke zu schliessen, indem man Analysten ins Marketing holt. Lustigerweise analysieren die dann meistens dieselben
Marketingdaten wie vorher, nur genauer. Die Verbindung zum Kunden baut niemand, weil sie niemandem gehört.

Bei Agenturen ist es noch deutlicher. Eine Agentur kann ein wunderschönes Creative machen, eine tolle Kampagne bauen
und viele Mediengruppen bedienen. Was sie nicht kann: das, was die Werbung bewirkt, mit dem verbinden, was danach
beim Kunden passiert. Die Kundendaten bekommt sie nämlich nie zu sehen, und das ist aus Sicht des Unternehmens auch
richtig so. Eigentlich gäbe es dafür eine
Lösung: sogenannte Data Clean Rooms, geschützte Umgebungen, in denen Unternehmen, Agenturen und Werbeplattformen ihre
Daten zusammenbringen können, ohne sie einander zu zeigen. In der Schweiz tun sich solche Lösungen aber noch sehr
schwer. Ob es an der Komplexität liegt oder an der Datenreife von Kunden, Agenturen und Publishern, ist ehrlich gesagt
nicht ganz klar. Vermutlich ist es beides.

## Was die Plattformen heute schon wissen, und was nicht

Einen Teil der Brücke gibt es schon. Man schickt beim Kauf mit, ob jemand für 10, 100 oder 1'000 Franken gekauft hat,
Google und Meta bekommen diesen Wert zurück und optimieren in diese Richtung. Das ist der ROAS aus dem
[letzten Beitrag](/blog/2026-12-10-vom-cpm-zum-kundenwert/#bezahlt-wird-für-den-umsatz-roas).

Hier steckt eine Falle, die man oft unterschätzt. Die KI der Plattformen optimiert sehr gut, aber nur auf das, was
man ihr füttert. Meldet man Anmeldungen, findet sie die billigsten Anmeldungen, inklusive aller, die nach einem
Monat wieder kündigen. Ob jemand bleibt, sieht Google nie. Das steht im Abo-System des Unternehmens.

Und es gibt noch eine zweite Lücke, die mit der Zeit zu tun hat. Oft kauft die bezahlte Werbung nur die Anmeldung,
und das eigentliche Abo kommt Wochen später über einen Newsletter oder ein Angebot auf der Website zustande. Zu dem
Zeitpunkt weiss niemand mehr, welche Kampagne die Person ursprünglich gebracht hat. Bezahlte Werbung sieht dann
kleiner aus, als sie ist, einfach weil ihr Beitrag unterwegs verloren geht.

## Bei Abos wird es richtig kompliziert

Bei digitalen Produkten im Abo, bei Zeitungen, Streaming oder Apps, entscheidet sich vieles in den ersten Tagen und
Wochen. Entweder es macht Klick, man versteht, was man da gekauft hat, und nutzt es. In der Produktsprache heisst
das [Aktivierung](https://amplitude.com/blog/pirate-metrics-framework), und der Moment, in dem es Klick macht, der Aha-Moment. Oder es macht nicht Klick, man ist
frustriert und beim nächsten Monats- oder Jahreszyklus wieder weg.

Dazu kommen die Leute, die ein Produkt mit Absicht nur kurz abonnieren, Studierende zum Beispiel, die immer wieder
das nächste günstige Angebot nehmen. Viele Anbieter haben Schnupperangebote, ein paar Wochen oder Monate für einen
kleinen Betrag. Das ergibt aber teilweise wenig Sinn: Man gibt viel Geld dafür aus, eine Person zu gewinnen, die
sogenannten Customer Acquisition Costs, und verliert sie im nächsten Moment wieder.

Viel schlauer wäre es, Leute zu gewinnen, die das teurere Abo nehmen und dann über Jahre bleiben. Besonders spannend
wird das, wenn ein Unternehmen sein Angebot gerade umbaut, etwa eine neue Premium-Stufe einführt und mehr Budget in
die Werbung steckt, um sie bekannt zu machen. Dann stellt sich die Frage ganz direkt: Bringen die teuren Anzeigen
auch die Kundinnen und Kunden für das teure Abo?

## Früh erkennen, wer bleibt

Nur bringt es nichts, das erst nach einem Jahr zu wissen. Man müsste schon früh erkennen, ob jemand eine gute Kundin
wird. Genau das ist der vorhergesagte Kundenwert.

Das heisst konkret: Man schaut sich an, was neue Kundinnen und Kunden in den ersten Tagen und Wochen tun. Welche
Abo-Stufe haben sie gewählt? Nutzen sie das Produkt, kommen sie wieder, haben sie die wichtigsten Funktionen
entdeckt? Solche frühen Signale verraten erstaunlich viel darüber, wer in einem halben Jahr noch dabei ist.

Das Werkzeug dafür sind Churn- oder Lifetime-Value-Modelle. Man trainiert sie auf den bestehenden Kunden, deren
Geschichte man schon kennt, und rechnet damit für jeden neuen Kunden aus, wie er sich voraussichtlich verhalten
wird. Ob das Modell etwas taugt, misst man am echten Wert nach drei, sechs und zwölf Monaten. Die frühen Signale sind für die Plattform, die schnell eine Antwort braucht. Der Wert nach Monaten
ist für die Entscheidung, wohin das Budget geht.

## Warum das Modell schwieriger ist, als es klingt

Jetzt könnte man sagen: Churn rechnen wir doch längst aus. Und das stimmt oft sogar. In vielen Unternehmen gibt es
Data Scientists, die Kündigungsraten berechnen und sie in die grossen Unternehmenskennzahlen einspeisen: pro
Kohorte (also pro Gruppe, die im selben Monat dazugekommen ist), pro Abo-Stufe, pro Region. Für die Geschäftsleitung ist das hilfreich. Für die Werbung bringt es aber
nichts.

Wo liegt also das Problem? Eine Werbeplattform kann mit einer Durchschnittszahl pro Region nichts anfangen. Sie
braucht den Wert auf Personenebene, und diese Person muss einer echten Kampagne zugeordnet sein, am besten sogar
der einzelnen Anzeigengruppe, die sie gebracht hat. Erst dann kann die Plattform lernen, welche Anzeigen die Leute
bringen, die bleiben.

Diese Zuordnung sauber herzustellen ist ehrlich gesagt oft komplizierter als das Modell selbst. Die Herkunft einer
Kundin steckt in den Parametern der Anzeige, die sie angeklickt hat. Diese Parameter müssen den ganzen Weg
überstehen: von der Website über den Bezahlvorgang bis ins CRM, wo am Ende der Kunde gespeichert wird. Und auf
diesem Weg geht ziemlich oft etwas verloren. Ein Formular, das die Parameter nicht weitergibt, ein Zahlungsanbieter,
der auf eine eigene Seite umleitet, ein CRM, das das Feld gar nicht kennt.

Hundertprozentig lösen lässt sich das nicht immer. Aber selbst das Machbare bleibt oft liegen, und zwar aus einem
ziemlich menschlichen Grund: Im Marketing fehlen meist die technischen Fähigkeiten, diesen Weg zu kontrollieren. Und
den Data Scientists fehlt die Motivation, manchmal auch das Wissen, ihn zu verfolgen, weil Anzeigen und Kampagnen
nicht zu ihrer Welt gehören. Also schaut niemand hin.

Dazu kommen zwei Hürden, die mit Technik wenig zu tun haben. Die erste ist die Grösse: Die Schweiz ist ein kleiner
Markt, und viele Kampagnen bringen pro Woche nur eine Handvoll Abschlüsse. Damit lernt weder ein Modell noch der
Gebotsalgorithmus von Google oder Meta viel. Die zweite ist das Neue: Für eine Premium-Stufe, die es erst seit ein
paar Wochen gibt, existiert noch keine Kundin, die schon ein Jahr dabei ist. Da muss man sich mit ähnlichen Angeboten
behelfen oder zuerst eine Weile Daten sammeln.

## Und genau dort liegt die Lücke

An diese Daten kommen weder Google noch Meta noch eine Agentur heran. Es sind unternehmensinterne Daten, die ein
Unternehmen am liebsten gar nicht preisgibt. Hier entsteht der Bruch zwischen Werbung und Kundendaten.

Lustigerweise sitzen die meisten, die sich darauf spezialisiert haben, im Ausland: [Churney](https://churney.io/) in Dänemark, [Voyantis](https://www.voyantis.ai/)
und [Pecan](https://www.pecan.ai/) in Israel und den USA. In der Schweiz kenne ich genau einen öffentlichen Fall, der in diese Richtung geht. Die
Agentur e-dialog hat 2023 für Manor den Customer Lifetime Value aus dem CRM in die Gebote von Googles
Display-Plattform eingespielt, und der Umsatz pro Werbefranken stieg laut e-dialog um 25 Prozent
([e-dialog](https://e-dialog.group/en/?p=13851)). Wohlgemerkt: Das war der bekannte Wert bestehender Kunden, kein
vorhergesagter Wert für neue. Und zuordnen liessen sich nur 33 Prozent, was gut zeigt, wie schwierig die
Verbindung zwischen Werbung und Kundendaten ist. Die Zurich Versicherung schreibt immerhin in einer
[Google-Fallstudie](https://business.google.com/de/think/ai-excellence/automatisierung-value-based-bidding/), sie prüfe,
wie Margen und Lifetime Value in ihre Gebote einfliessen können. Im Ausland ist man weiter: Vodafone Italien hat den
Kundenwert für Mobil- und Festnetzabos vorhergesagt, ins Bieten von Google gegeben und im Test 79 Prozent mehr
Abschlüsse erzielt
([Jellyfish](https://jellyfish.com/en-us/success/vodafone-italy-drives-79-increase-in-saleswith-predictive-model-value-based-bidding/)).
Für Handyabos, Fitnessstudios, Streaming oder Apps in der Schweiz, also genau dort, wo sich der Wert eines Kunden erst
über Monate zeigt, ist mir bisher nichts Öffentliches bekannt.

Was es dafür braucht, ist jemand, der beide Sprachen spricht, Marketing und Data Science, ob im eigenen Team oder von
aussen. Der erste Schritt ist dabei ganz unspektakulär: herausfinden, wo die Herkunft eines Kunden auf dem Weg von der
Anzeige ins Abo-System verloren geht. Erst wenn jede Kundin die Kampagne mitträgt, die sie gebracht hat,
lohnt sich ein Modell. Das rechnet dann im Data Warehouse für jeden neuen Kunden den vorhergesagten Kundenwert aus,
und dieser Wert geht zurück an die Plattform, bei Meta etwa über die Conversions API, eine Schnittstelle, über die ein Unternehmen
Daten direkt von seinem Server an Meta schickt
([Meta](https://developers.facebook.com/documentation/ads-commerce/conversions-api/guides/predicted-lifetime-value)),
bei Google über nachträglich angepasste Conversion-Werte
([Google](https://support.google.com/google-ads/answer/7686447)). Fürs automatische Bieten zählen solche
Anpassungen bei Google übrigens nur in den ersten sieben Tagen nach der Conversion, ein weiterer Grund, warum die
frühen Signale so wichtig sind.

Ein ehrlicher Hinweis dazu: Mit dem Wert gehen auch Kennungen an die Plattform, damit sie den Kunden zuordnen kann.
Die sind gehasht, also in eine unlesbare Zeichenfolge umgerechnet, aber gehasht ist nicht anonym: Wer dieselbe
E-Mail-Adresse kennt, kommt auf dieselbe Zeichenfolge. Das gehört deshalb nur mit Einwilligung und mit dem Segen der
Datenschutzverantwortlichen gemacht.

So lernen die Plattformen, einem Unternehmen genau die Leute zu schicken, die wirklich einen Wert für es haben. Das
geht aber nur, wenn jemand die Unternehmensdaten mit den Marketingdaten verbindet. Und das passiert in den wenigsten
Fällen.

## Was nehme ich mit?

1. **Das Modell ist der leichte Teil.** Schwierig ist, dass Marketing und Kundendaten zusammenkommen, weil sie
   in zwei Welten leben und die Verbindung niemandem gehört.
2. **Die KI optimiert auf das Signal, das man ihr gibt.** Wer Anmeldungen meldet, bekommt billige Anmeldungen.
3. **Erst taggen und verbinden, dann vorhersagen.** Solange die Herkunft eines Kunden unterwegs verloren geht, hilft
   auch das beste Modell nichts.

Ich würde mein Geld darauf wetten, dass in ein paar Jahren nicht die Firmen mit dem grössten Werbebudget am meisten
aus ihren Anzeigen holen, sondern die, bei denen Marketing und Data Science am selben Tisch sitzen.

Ich freue mich auf eure Kommentare und Anregungen!
