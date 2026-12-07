---
title: "Prüfen, erklären, verkaufen: Drei Rollen für Data Scientists, wenn Claude die Abfragen schreibt"
description: "Wer früher eine Zahl wollte, wartete zwei Wochen auf das Datenteam. Heute fragt er Claude. Was bleibt dann für Data Scientists? Ein Gespräch mit einem Data Engineer aus Minnesota über drei mögliche Rollen: den Evaluator, den Übersetzer und den Unternehmer, und darüber, wie lange jede davon trägt."
pubDate: 2026-12-08
readTime: 7
category: "KI & Strategie"
tags: ["Data Science", "Karriere", "AI", "Evals", "Data Literacy", "Marketing", "Datapeople"]
cover: "../../assets/blog/drei-rollen-cover.png"
draft: false
---

**Stand:** Dezember 2026 · **Autor:** Thomas Ebermann · **Lesedauer:** ca. 7 Minuten

Vor ein paar Tagen hatte ich ein Gespräch mit [Ryan Brown](https://www.linkedin.com/in/ryan-brown-306b4097/), einem
Data Engineer aus Minnesota. Wir kennen uns aus einer
kleinen Gruppe, die sich einmal im Monat online austauscht. So haben wir eine Stunde lang über die Frage geredet,
die uns beide gerade umtreibt: Was
bleibt von unserem Beruf, wenn ein Modell die Abfragen schreibt?

## Die Frage hinter der Frage

Ryan hat es so beschrieben: Wer früher eine Zahl wollte, hat eine Anfrage ans Datenteam gestellt. Die Antwort kam
nach zwei, drei Wochen, meistens zusammen mit fünfzehn Rückfragen. Heute fragt dieselbe Person Claude und hat die
Zahl in einer Minute. Ob sie stimmt, ist eine andere Frage. Das merkt man oft erst, wenn die Zahl schon in einer
Präsentation für die Geschäftsleitung steht.

Wir haben auch über die Kosten geredet. Ein Abo für 200 Dollar im Monat ist stark subventioniert. Sam Altman hat
das für [ChatGPT Pro Anfang 2025 selbst eingeräumt](https://x.com/sama/status/1876104315296968813). Und Ryan hatte
eine Schätzung der Analysten von [SemiAnalysis](https://newsletter.semianalysis.com/p/anthropic-subscriptions-offer-5x)
gesehen: Ein Claude-Max-Abo enthält, zu API-Preisen gerechnet, Tokens im Wert von rund 8000 Dollar im Monat, beim
ChatGPT-Pro-Abo sind es gar rund 14'000. Für eine Einzelperson ist das absurd. Für eine Firma, die zwischen diesem
Betrag und einem Gehalt von 150'000 im Jahr wählt, ist es das nicht mehr.

Bei [Datapeople](/#about) reden wir über dasselbe Thema, und wir sind uns in der Gilde ehrlich gesagt nicht einig.
Drei Rollen sind in unseren Diskussionen immer wieder aufgetaucht. Ich habe sie Ryan vorgestellt, und er hat jede
davon gründlich auseinandergenommen.

## 1. Der Evaluator: die Maschine überwachen

Meine erste Antwort war: Wir werden zu den Leuten, die prüfen. Das heisst, wir bauen Systeme, die automatisch
kontrollieren, ob das, was ein Modell ausgibt, ungefähr stimmt. Man setzt die Umgebung sauber auf, gibt viel
Kontext mit und lässt im Hintergrund laufend Abfragen gegen das Data Warehouse laufen, die die Ergebnisse gegen
bekannte Werte prüfen. Das ist im Grunde das Muster aus der Softwareentwicklung: Continuous Integration mit
möglichst vielen Tests, angewendet auf Daten. Dass Evaluieren von LLMs zum eigenen Lehrfach geworden ist, sieht
man daran, dass selbst [O'Reilly](https://www.oreilly.com/live-events/evaluating-large-language-models-llms/0642572013878/)
dazu ein eigenes Format im Programm hat.

Eine Firma, die früher vier Analysten hatte, braucht dann vielleicht noch einen, plus jemanden, der die Maschine
am Laufen hält. Für diese Person steigt der Wert eher, weil sie die Arbeit von mehreren absichert.

Ryan hat das um einen Punkt ergänzt, den unsere Branche gut kennt: Technisch korrekt reicht nicht, die Zahl muss
auch fachlich stimmen. Wenn fünf Leute fünf Definitionen von Umsatz haben, kann kein Test sagen, welche die
richtige ist. Mit AI wird diese Frage noch wichtiger, weil das Modell jede der fünf Definitionen gleich
überzeugend ausrechnet. Genau solche Definitionen sauber zu vereinbaren, ist das Thema unseres
[nao-Projekts für ein Schweizer KMU](/blog/agentic-bi-für-kmu-in-der-praxis_-ein-schweizer-saas-fall-mit-nao/).

Dann hat er eine Geschichte erzählt, die mich nachdenklich gemacht hat. Sein Arbeitgeber hat ihn an einen
zweitägigen Workshop von Anthropic nach San Francisco geschickt, Thema Evals. Er hat die Übungsaufgabe Claude
übergeben, das Modell hat vier, fünf Stunden daran gearbeitet und kam mit Ergebnissen zurück, die alle Vorgaben
erfüllten. Ryan war am ersten Tag fertig. Sein Fazit: Diese Evals tragen vielleicht noch ein paar Jahre.

Ich sehe das ähnlich. Für die nächsten zwei, drei Jahre ist das eine gute Herausforderung. Was danach kommt, weiss ich nicht,
dafür verschiebt sich gerade zu viel zu schnell.

## 2. Der Übersetzer: Daten und AI verständlich machen

Die zweite Rolle wechselt die Richtung, weg vom Technischen, hin zum Erklären. Man bringt den Leuten im
Unternehmen bei, welche Daten es gibt, wofür sie da sind und warum es wichtig ist, dass sie stimmen. Halb im Scherz
haben wir das bei uns „Data Scrum Master" genannt. Dazu gehört auch etwas, das ich „die Karte kennen" nenne: einen
breiten Überblick über Methoden, Statistik und Werkzeuge zu haben und sagen zu können, wie man ein Ziel mit Daten
überhaupt erreichen könnte.

Hier hat Ryan sofort zugestimmt, und zwar mit Beispielen aus seiner eigenen Woche. Nach unserem Gespräch fuhr er
ins Büro, um einer Kollegin aus der Business Analytics ein System zu zeigen, das er gebaut hatte. Den Code hätte
sie seit Wochen im Repository gehabt. Sie wollte trotzdem, dass jemand neben ihr sitzt und sie durchführt. Und ein
Berater, mit dem er zusammenarbeitet, hat ihn gebeten, ihm ein kleines CRM für seine Kaltakquise zu bauen. Das
hätte der Berater mit Claude auch selbst geschafft. Ryan hat dafür ein Wochenende lang mit ihm daran gesessen und
am Ende geprüft, dass der ganze Ablauf von vorne bis hinten funktioniert.

Jemand, der mehr weiss und sofort Rückmeldung geben kann, ist etwas wert, auch wenn es zum selben Thema ein
YouTube-Tutorial gibt. Und diese Rolle lässt sich gut mit der ersten kombinieren: Man zeigt, wie man von A nach B
kommt, und stellt gleichzeitig sicher, dass das Ergebnis stimmt.

Mein Kollege aus der Gilde, Thomas Massie, hat sich mit genau dieser Rolle beschäftigt. In
[The two skills needed to run an analysis with AI](/blog/2026-11-14-two-skills-for-ai-analysis/) beginnt er mit
derselben Szene wie Ryan, der Anfrage ans Datenteam, die heute niemand mehr stellt. Er trennt dann zwei Fähigkeiten:
Data Literacy heisst, eine Frage gut zu stellen und eine Zahl ehrlich zu lesen. AI Fluency heisst zu wissen, wie
diese Systeme scheitern und wann man ihnen nicht trauen sollte. Die ausführliche Fassung mit den Studien dazu steht in
[The Two Literacies Business Now Runs On](/blog/2026-12-03-data-literacy-ai-fluency/).

## 3. Der Unternehmer: näher an den Umsatz

Die dritte Rolle beschäftigt mich selbst am meisten. Man bewegt sich aus der Datenrolle heraus nach oben, Richtung
Geschäft. Zum Beispiel in eine Produktrolle: Für jemanden, der Daten versteht, ist es einfacher, die Produktseite zu
lernen, als für eine Produktperson, sich in Daten einzuarbeiten. Und wenn man heute mit AI fast alles bauen kann,
warum dann nicht gleich den ganzen Weg gehen, Marketing und Vertrieb eingeschlossen, und mit dem eigenen Produkt an
den Markt?

Ryan nannte das „Full-Stack Data", in Anlehnung an den Full-Stack-Entwickler. Er hat das Argument noch zugespitzt:
Ein Modell kann keine Nachfrage erzeugen, und es kann keine strategische Entscheidung treffen, für die jemand
geradestehen muss und von der jemand profitiert. Genau dort will er künftig mehr Zeit verbringen.

Lustigerweise sind wir beide beim selben Thema gelandet. Ryan hat selbst bemerkt, dass alle, mit denen er
zuletzt geredet hat, im Marketing arbeiten. Das stimmt: Marketing ist die Funktion, die am direktesten am
Umsatz hängt. Ich baue gerade eine Werbemaschine für kleine Geschäfte wie den Schuhladen um die Ecke. In einer
Agentur sassen früher mehrere Berater mindestens eine Woche an dieser Arbeit: recherchieren, Blickwinkel finden,
Anzeigen entwerfen und messen, ob sie etwas bringen. Allein die Messung, etwa mit
[Marketing Mix Modeling](/blog/2026-12-05-mmm-wahrheitstest/), wurde früher als Modul für 100'000 im Jahr
verkauft. Und das Verbinden des Shops auf Serverseite mit der
[Conversions API](https://developers.facebook.com/docs/marketing-api/conversions-api/) von Meta wurde gern für
10'000 CHF aufwärts angeboten, einfach weil es mühselige Arbeit ist, die verschiedenen Systeme korrekt
miteinander zu verbinden. [Meta selbst rechnet](https://www.facebook.com/business/help/433493041367251) für den
Aufbau durch eine Agentur mit zwei bis vier Wochen. Die Maschine macht all das heute in einem Durchgang. Ich habe Ryan ein Beispiel gezeigt, für einen
Schuhladen direkt in meiner Nachbarschaft, mit einem Budget so klein, dass keine Agentur tätig werden kann, schon
allein wegen der Lohnkosten.

Die Leute zahlen für ein Ergebnis. Wenn ich 10'000 ausgebe und 20'000 zurückbekomme, ist mir egal, wie viele
Stunden darin stecken. Der Aufwand, den eine Agentur dafür hat, ist dabei fast nebensächlich geworden. Genau er
ist um den Faktor 10 gesunken, und die wenigsten haben es bemerkt.

## Was ich daraus mitnehme

Keine der drei Rollen ist eine sichere Antwort. Der Evaluator hat vielleicht noch ein paar Jahre, die anderen
beiden hängen weniger an den Modellen und mehr an Menschen und am Geschäft. Ich glaube, die meisten von uns werden
eine Mischung machen: prüfen, erklären und näher an den Umsatz rücken.

Am meisten beschäftigt mich aus dem Gespräch aber etwas anderes. Wir werfen Führungskräften gerne vor, dass sie Geld
auf ein Problem werfen und hoffen, dass es verschwindet. In unserem eigenen Umbruch machen wir es oft genauso: Wir
kaufen den nächsten Kurs und hoffen, dass er die Arbeit für uns erledigt. Weiter kommt man aber nur, wenn man die
Arbeit selbst macht.

Wie seht ihr das? Welche der drei Rollen passt zu euch, oder fehlt eine vierte?
