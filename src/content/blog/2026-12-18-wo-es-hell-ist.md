---
title: "Wo es schön hell ist: Warum KI-Demos die älteste Frage im Marketing nicht beantworten"
description: "Der Feed ist voll mit KI-Demos. Keine davon beantwortet die Frage, auf welchem Kanal das Werbebudget Kundinnen und Kunden kauft, die bleiben. Was eine Studie mit Kunststudierenden aus den 1960er-Jahren, ein Betrunkener unter einer Laterne und zwei getrennte Datensysteme damit zu tun haben."
pubDate: 2026-12-18
readTime: 7
category: "Marketing"
tags: ["Marketing", "KI", "Problem Finding", "Attribution", "Customer Lifetime Value", "Churn", "Datenstrategie"]
cover: "../../assets/blog/wo-es-hell-ist-cover.png"
---

**Stand:** Dezember 2026 · **Autor:** Thomas Ebermann · **Lesedauer:** ca. 7 Minuten

Mein LinkedIn-Feed sieht diese Woche so aus: eine Astra-6.3-Demo nach der anderen. Jemand hat Zürich aus der
Iso-Perspektive in sechs Milliarden Polygonen nachbauen lassen. Jemand anderes hat eine Handschrifterkennung gebaut,
die nur die Spitze des Stifts sieht. Ein Dritter hat bunte Schnipsel zum Bewegen gebracht, und wenn er anhält,
verschwindet die Figur.

Das ist alles beeindruckend, und ich verstehe die Freude daran. Aber einen Post habe ich in diesem Feed noch nie
gesehen: „Ich gebe Millionen im Jahr für Klicks auf meine Kampagnen aus und habe keine Ahnung, warum die Leute nicht
bleiben.“ Dort geht es um echtes Geld und echte Kunden. Und genau diese Frage beantwortet keine der Demos. Warum das so
ist, hat mir ein [Text von Rachel Thomas](https://www.fast.ai/posts/2026-12-09-problem-finding/) klarer gemacht als alles, was ich dazu in letzter Zeit gelesen habe.

## Die älteste Frage im Marketing

Die Frage ist älter als jedes Sprachmodell. „Die Hälfte meines Werbebudgets ist verschwendet. Ich weiss nur nicht,
welche Hälfte.“ Der Satz wird dem Warenhausunternehmer [John Wanamaker](https://en.wikipedia.org/wiki/John_Wanamaker) zugeschrieben, und er ist über hundert Jahre
alt. Im [ersten Teil dieser Serie](/blog/2026-12-10-vom-cpm-zum-kundenwert/) habe ich dreissig Jahre Werbemetriken
durchgegangen, vom ersten Banner bis zum ROAS. Jede neue Metrik hat die Frage ein Stück genauer gestellt. Beantwortet
hat sie keine, weil alle beim ersten Kontakt aufhören zu zählen.

Bei Abos wird die Frage besonders konkret: Auf welchem Kanal kauft mein Budget Abonnentinnen und Abonnenten, die
bleiben? Nicht die, die sich für einen Franken anmelden und nach dem Probemonat kündigen, sondern die, die das teurere
Abo nehmen und jahrelang dabei sind.

Mit Rechenkraft hat das wenig zu tun. Die Antwort besteht aus zwei Hälften, und die liegen in zwei Systemen:

- **In den Werbeplattformen und bei der Agentur:** Ausgaben, Klicks und Anmeldungen pro Kampagne.
- **Im Abo-System:** wer bleibt, wer kündigt und wer in die teurere Stufe wechselt.

Ein besseres Modell verbindet diese zwei Hälften nicht. Das muss jemand bauen.

## Was die Forschung über gute Probleme weiss

Rachel Thomas, Mitgründerin von fast.ai, hat ihren Text
[AI Undermines Decades of Research on Effective Problem Solving](https://www.fast.ai/posts/2026-12-09-problem-finding/) aus ihrer Keynote im
[Education Track der NeurIPS 2026](https://neurips-education-track.github.io/2026/) entwickelt. Ihre These: Das
Schwierigste an den meisten Problemen ist nicht, sie zu lösen. Das Schwierigste kommt davor, nämlich das richtige
Problem zu finden. Die heutigen KI-Modelle sind aber genau dafür gebaut, ein klar definiertes Problem mit klaren
Rahmenbedingungen zu nehmen und eine Lösung auszugeben.

Sie belegt das mit einer [Studie aus den 1960er-Jahren](https://thereader.mitpress.mit.edu/the-1960s-art-school-experiment-that-redefined-creativity/).
Die Psychologen Jacob Getzels und [Mihaly Csikszentmihalyi](https://de.wikipedia.org/wiki/Mihaly_Csikszentmihalyi)
(der mit dem [Flow](https://de.wikipedia.org/wiki/Flow_(Psychologie))) gaben Studierenden der
[School of the Art Institute of Chicago](https://www.saic.edu/) eine Stunde Zeit für eine Skizze. Dafür konnten sie
aus 27 Gegenständen wählen.

- Die eine Hälfte hat schnell ein paar Gegenstände ausgewählt, arrangiert und angefangen zu zeichnen.
- Die andere Hälfte hat viel länger ausprobiert: Gegenstände ausgetauscht, neu angeordnet, das Material gewechselt,
  radiert und von vorne begonnen. Manche haben bis zu 50 der 60 Minuten damit verbracht.

Eine Jury aus Kunstkritikern hat die Bilder der zweiten Gruppe als origineller und ästhetisch überzeugender bewertet.
Fünf Jahre nach dem Abschluss hatten diese Leute die erfolgreicheren Karrieren. Und wer am schnellsten losgelegt
hatte, war am ehesten ganz aus der Kunst verschwunden.

Thomas zeigt, dass sich das in anderen Feldern wiederholt. In einer
[klassischen Studie aus der Molekularbiologie](https://onlinelibrary.wiley.com/doi/10.1207/s15516709cog1703_3) blieben
die Teilnehmenden stecken, die sich fragten „Welches Gen ist der Aktivator?“. Weiter kamen die, die breiter fragten:
„Was erklärt diese Anomalie?“ Sie fanden heraus, dass es gar nicht um Aktivierung ging, sondern um Hemmung. Und im
Industriedesign hat man gesehen, dass sich
[Problem und Lösung gemeinsam entwickeln](https://papers.cumincad.org/data/works/att/62a1.content.pdf), etwa bei
[Profi-Designern, die neue Abfalleimer für einen niederländischen Zug entwerfen sollten](https://oro.open.ac.uk/3278/).

Den Satz, der mir am meisten geblieben ist, zitiert sie von Diogo Almeida. In Anlehnung an Rich Suttons
[„The Bitter Lesson“](http://www.incompleteideas.net/IncIdeas/BitterLesson.html) nennt er es
[die bitterste Lektion von allen](https://www.completeskeptic.com/p/the-bitterest-lesson): dass die richtige Aufgabe
wichtiger ist als Daten, Rechenleistung und Algorithmen. Oder wie es in einem
[Paper heisst, das Thomas zitiert](https://openreview.net/pdf/c0833e1fef52e998ef8d65944caaa3aae0eaa35c.pdf): Unsere
heutigen Ansätze optimieren womöglich sehr selbstbewusst in einem Raum, der das gar nicht enthält, was wir am
dringendsten finden müssten.

## Der Betrunkene unter der Laterne

Mich erinnert das an eine Geschichte, die ich seit Jahren erzähle. In der Forschung heisst das Muster
[Streetlight-Effekt](https://en.wikipedia.org/wiki/Streetlight_effect). Ein Betrunkener sucht nachts unter einer
Laterne seine Schlüssel. Ein Polizist hilft ihm eine Weile und fragt dann: „Sind Sie sicher, dass Sie die Schlüssel
hier verloren haben?“ Sagt er: „Nee, die habe ich da hinten im Busch verloren.“ „Aber warum suchen wir dann hier?“
„Weil es hier bei der Laterne so schön hell ist.“

Die KI-Demos sind im Moment die hellste Laterne, die es gibt. Jede Woche kommt ein neues Modell, und jedes macht das
Licht noch etwas heller. Man kann dort wunderbar suchen, und man findet auch ständig etwas. Nur nicht die Schlüssel.

## Die Schlüssel liegen zwischen zwei Systemen

Ich habe unter beiden Laternen gearbeitet. In der Agentur hatte ich jede Kampagnenzahl und keine Kundendaten. Im
Medienhaus hatte ich die Kundinnen und Kunden und wusste nicht, woher sie kamen. Die Frage von Wanamaker lag an beiden
Orten im Dunkeln dazwischen. Die Verbindung, die sie beantwortet hätte, hat niemand gebaut, weil sie keiner der beiden
Seiten gehört.

Lustigerweise passt hier auch die bitterste Lektion. Die KI von Google und Meta optimiert sehr gut, aber nur auf das,
was man ihr füttert. Meldet man Anmeldungen, findet sie die billigsten Anmeldungen, inklusive aller, die nach einem
Monat wieder kündigen. Sie optimiert also sehr selbstbewusst in genau dem Raum, in dem die Antwort nicht liegt. Wie man
ihr stattdessen den vorhergesagten Kundenwert gibt, habe ich im
[zweiten Teil](/blog/2026-12-14-vorhergesagter-kundenwert/) beschrieben. Auch das geht aber erst, wenn die zwei Hälften
verbunden sind.

## Wofür ich die KI hier einsetzen würde

Das heisst nicht, dass KI hier nichts zu suchen hat. Thomas unterscheidet mit [Arvind Narayanan](https://www.cs.princeton.edu/~arvindn/talks/icml-2026-annotated-slides/)
von der Princeton University [zwei Arten, mit KI zu arbeiten](https://x.com/random_walker/status/2087598781436944399):
delegieren und zusammenarbeiten. Delegieren lohnt sich bei klar definierten
Aufgaben. Zusammenarbeiten lohnt sich dort, wo das Ziel sich unterwegs noch verändert, also genau beim Finden des
richtigen Problems. Bei fast.ai bauen sie mit [SolveIt](https://solve.it.com/) ein Werkzeug, das genau so arbeitet: in
kleinen Schritten, bei denen sich Frage und Lösung gemeinsam entwickeln.

Bei der Frage nach dem Kundenwert ist der erste Schritt dabei ganz unspektakulär: herausfinden, wo die Herkunft einer
Kundin auf dem Weg von der Anzeige ins Abo-System verloren geht. Das ist kein Prompt, sondern Detektivarbeit in den
eigenen Systemen. Dabei kann eine KI eine gute Gesprächspartnerin sein. Die Arbeit im Busch nimmt sie einem aber nicht
ab.

## Was nehme ich mit?

1. **Die richtige Frage ist der schwierige Teil.** Das gilt für Kunststudierende genauso wie fürs Marketing. Ein
   Modell löst die Aufgabe, die man ihm stellt. Welche Frage die richtige ist, entscheidet es nicht.
2. **Die Antwort auf die Kanalfrage liegt in zwei Systemen.** Kampagnendaten und Abo-Daten müssen zusammenkommen,
   sonst hilft auch das beste Modell nichts.
3. **Ein helleres Licht macht die Suche nicht richtiger.** Wer unter der Laterne sucht, findet immer etwas. Die Frage
   ist, ob es das ist, was er verloren hat.

Ein neues Modell macht die Laterne heller. Die Schlüssel liegen trotzdem im Busch.

Wer tiefer einsteigen will: Lest unbedingt den [ganzen Text von Rachel Thomas](https://www.fast.ai/posts/2026-12-09-problem-finding/). Im
[zweiten Teil ihrer Serie](https://www.fast.ai/posts/2026-12-15-ai-miserable/) geht es darum, was die KI-Entwicklung
mit der Forschung über menschliches Glück macht.

Ich freue mich auf eure Kommentare und Anregungen!
