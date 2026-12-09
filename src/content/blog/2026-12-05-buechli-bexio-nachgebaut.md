---
title: "Wir haben bexio nachgebaut: Buchhaltung als Text, bedient mit Claude"
description: "Im letzten Beitrag habe ich gefragt, ob man eine Buchhaltungssoftware wie bexio einfach nachbauen kann. Vier Tage später gibt es buechli: Offerten, die mit einem Satz zur QR-Rechnung werden, Bankimport, Belege per Handy und Jahresabschluss, alles als Text in git und ohne eigene Oberfläche. Ein ehrlicher Vergleich, was gleichwertig ist und was fehlt."
pubDate: 2026-12-05
readTime: 10
category: "KI-Werkzeuge"
tags: ["Claude", "Buchhaltung", "KMU", "Beancount", "Open Source"]
cover: "../../assets/blog/buechli-cover.png"
---

**Stand:** Dezember 2026 · **Autor:** Thomas Ebermann · **Lesedauer:** ca. 10 Minuten

Im [letzten Beitrag](/blog/buchhaltung-mit-claude/) habe ich beschrieben, wie ich die Buchhaltung unserer kleinen Firma an einem Montag mit Claude aufgeräumt habe. Am Schluss stand eine Frage, die mir seither nicht mehr aus dem Kopf ging: Könnte man die Funktionen einer Buchhaltungssoftware wie bexio einfach nachbauen, zumindest den Teil, den eine Firma mit ein paar hundert Buchungen im Jahr wirklich braucht?

Die kurze Antwort ist ja, mit Einschränkungen. Die längere steht in diesem Beitrag. Vier Tage später gibt es [buechli](https://plotti.github.io/buechli/): Offerten, QR-Rechnungen, Mahnungen, Bankimport, Belege per Handy und Jahresabschluss für den Treuhänder. Es ist Open Source, und unsere eigene Buchhaltung 2025 liegt bereits darin.

**Zum Ausprobieren:** Der Code liegt offen auf [github.com/plotti/buechli](https://github.com/plotti/buechli), installiert ist es mit zwei Zeilen in Claude Code. Wie, steht am Ende des Beitrags.

## Was wollen Leute eigentlich von bexio?

Bevor ich irgendetwas gebaut habe, wollte ich wissen, was ich da eigentlich nachbaue. Also habe ich rund 580 öffentliche Bewertungen und Diskussionen eingesammelt: 347 von Trustpilot, dazu Capterra, App Store, Google Play und Reddit. Der Schnitt auf Trustpilot liegt bei 2.6 Sternen.

Lustigerweise drehen sich die meisten Beschwerden gar nicht um Buchhaltung. Am häufigsten geht es um den Support (rund 110 Erwähnungen), dann um Verträge und Kündigungen (75), um Fehler beim Bankabgleich (50) und um Preiserhöhungen (40). Geschätzt wird vor allem, dass man ohne Buchhaltungswissen zurechtkommt. Man muss dazusagen: Auf Trustpilot schreibt eher, wer sich ärgert. Die Zahlen sind also eine Richtung, keine Umfrage.

Für mich hiess das: Das Rechnen ist nicht das Problem. Das Problem ist alles drumherum, und genau da hat ein Werkzeug ohne Abo, ohne Vertrag und ohne Hotline einen eingebauten Vorteil.

## Keine Web-App, sondern Text und ein paar Anleitungen

Früher hätte ich so etwas als Web-App gebaut: Datenbank, Login, Formulare, ein Dashboard. Heute halte ich das für eine kleine Firma für den falschen Weg, und zwar weil die Oberfläche bei mir inzwischen Claude ist.

buechli besteht im Grunde aus drei Teilen:

1. **Die Buchhaltung ist eine Textdatei** im [Beancount](https://beancount.github.io/)-Format, die Belege liegen als PDF daneben, und git hält jede Änderung fest. Das heisst, man kann die Buchhaltung in zehn Jahren noch mit jedem Editor lesen, auch ohne buechli.
2. **Sieben Skills** sind Anleitungen für Claude Code: buchen, Bankauszüge importieren, Offerten und Rechnungen, Belege, prüfen, Abschluss, einrichten. Darin steht zum Beispiel, dass Claude nichts verschickt, ohne vorher zu fragen, und nie einen Beleg erfindet.
3. **Ein kleines Python-Programm** rechnet, prüft und erzeugt Dokumente.

Den dritten Teil habe ich mir lange überlegt. Wenn sowieso alles ein Prompt ist, wozu dann noch Code? Weil ein Sprachmodell sich bei einer Addition vertippen kann und eine Buchhaltung auf den Rappen stimmen muss. Weil ein QR-Zahlteil einer Norm folgt und nicht „meistens" stimmen darf. Und weil manches ganz ohne Claude laufen soll, etwa der Telegram-Bot, und damit nichts vom Claude-Kontingent kostet. Die Arbeitsteilung ist deshalb: Claude versteht, fragt nach und entscheidet mit mir. Das Programm rechnet. Ich tippe keinen einzigen Befehl, ich rede nur.

## Von der Offerte zur Rechnung

Bisher waren das bei uns getrennte Schritte: die Offerte aus einer Vorlage, die Rechnung separat, und ob eine Offerte schon verrechnet war, musste man nachschauen. Mit buechli sieht der Weg von der Anfrage bis zur bezahlten Rechnung so aus:

„Schreib der Beispiel AG eine Offerte für einen Teamevent am 15. Mai, 25 Leute." Claude nimmt die Preise aus unseren Angebotsdateien, nicht aus dem Kopf, und zeigt mir eine Vorschau. Auf der ersten Seite stehen Datum, Ort, Teilnehmende und die Positionen, auf der zweiten unsere Bedingungen und ein Feld zum Unterschreiben. Verschickt wird sie erst, wenn ich Ja sage.

![Offerte mit Details, Positionen mit Beschreibung, inklusive Leistungen und Gültigkeit, erzeugt aus einem Satz an Claude](../../assets/blog/buechli-offerte.png)

Sagt der Kunde zu und ist der Anlass vorbei, reicht ein Satz: „Mach aus der Offerte die Rechnung." Daraus wird eine QR-Rechnung mit denselben Positionen und dem Vermerk „Gemäss Offerte", gleich verbucht. Die Offerte steht danach auf „verrechnet", ein zweites Mal geht nicht. Kommt das Geld, ordnet der Bankimport die Zahlung über die QR-Referenz der Rechnung zu. Bleibt es aus, zeigt mir Claude auf Nachfrage, wer gemahnt werden kann, und schreibt die Zahlungserinnerung mit neuem QR-Zahlteil.

## Und der Rest

Ein paar weitere Sätze, wie sie im Alltag vorkommen:

- „Hier ist der PostFinance-Export vom November." Was schon gebucht ist, wird erkannt, der Rest vorgeschlagen. Nachfragen kommen gesammelt: „Shell 74.20, geschäftlich oder privat?"
- „Welche Belege fehlen noch?" Claude sucht im Gmail-Postfach nach Händler und Zeitraum und übernimmt nur, was eindeutig passt.
- „Mach den Abschluss für den Treuhänder." Abschreibungssätze und Abgrenzungen fragt Claude nach, am Ende liegt ein Paket mit Jahresrechnung, Kontoblättern als Excel und allen Belegen als ZIP bereit.

Dazu kommt ein Telegram-Bot, von dem ich mir am meisten verspreche. Ich fotografiere eine Quittung, schicke sie ihm mit einem Satz wie „Schrauben fürs Material", und eine Minute später ist sie der richtigen Buchung zugeordnet. Mit `/saldo` sehe ich den Kontostand, und Fragen wie „Wie viel haben wir dieses Jahr für Software ausgegeben?" beantwortet eine Claude-Routine in der Cloud, nur lesend. Gebucht wird nie per Telegram, das passiert am Rechner, wo ich sehe, was Claude tut.

## Der ehrliche Vergleich

Ich habe 31 Funktionen von bexio genommen und für jede aufgeschrieben, was buechli dafür hat. Ergebnis: 16 gleichwertig, 8 anders gelöst, 7 gibt es nicht.

| bexio | buechli | |
|---|---|---|
| Offerten, in Rechnung umwandeln | Offerte mit Bedingungen und Unterschriftsfeld, ein Satz macht die Rechnung daraus | gleichwertig |
| QR-Rechnungen, Serien, wiederkehrend, Mahnwesen | alles da, Versand per Mail erst nach OK | gleichwertig |
| Bankabgleich | Export hochladen, Vorschläge, Zahlungen über die QR-Referenz zugeordnet | gleichwertig |
| Live-Bankanbindung | gibt es nicht, einmal im Monat den Export herunterladen | fehlt |
| Belege scannen per App | Foto an den Telegram-Bot | gleichwertig |
| Archiv nach GeBüV | jedes Jahr wird mit Fingerabdrücken aller Dateien gesperrt | gleichwertig |
| Treuhänder-Zugang | kein Login, dafür ein Paket mit PDF, Excel und Belegen | anders |
| MWST-Abrechnung | gibt es nicht, Pflicht erst ab CHF 100'000 Umsatz | fehlt |
| Lohn, Lager, Projekte | gibt es nicht und ist nicht geplant | fehlt |
| Mehrere Benutzer mit Rechten | gibt es nicht, gedacht für ein bis zwei Personen | fehlt |

Die Lücken sind kein Versehen. Wer Angestellte hat oder MWST abrechnen muss, ist mit bexio, Banana oder einem Treuhänder besser bedient. buechli ist für Kleinfirmen gebaut, die ein Konto, eine Karte und ein paar hundert Buchungen im Jahr haben. Für die reicht es, und zwar ohne Abo: bexio kostet laut Preisvergleichen ab 42 Franken im Monat für das Paket mit Bankabgleich. Bei buechli bezahle ich das Claude-Abo, das ich sowieso habe, der Rest läuft auf Gratis-Stufen.

## Was schiefging

Es wäre unehrlich, nur die Erfolge aufzuzählen. Drei Dinge sind mir in diesen vier Tagen passiert:

**Die automatische Belegzuordnung lag zuerst daneben.** Um sie zu testen, habe ich bei allen 65 Belegen aus 2025 die Verknüpfung gelöst und sie neu zuordnen lassen. Die erste Version hatte acht falsche Zuordnungen, alles Abos mit jeden Monat gleichem Betrag: Eine Rechnung für „14. September bis 14. Oktober" hat das Programm der Oktober-Buchung zugeschlagen. Falsch verknüpft ist schlimmer als gar nicht verknüpft. Jetzt zählt das Datum hinter „Rechnungsdatum", der Händler muss immer passen, und im Zweifel wird nichts verknüpft. Ergebnis: 44 richtig, 0 falsch, 21 bleiben zur Klärung liegen.

**Beim Jahreswechsel hätte ich alles verdoppelt.** Meine erste Anleitung sagte, man solle per 1. Januar einen Saldovortrag buchen, wie in der alten Tabelle. Beancount führt die Salden aber selbst über die Jahre weiter. Das ist mir erst beim Testen aufgefallen, bevor es echte Zahlen getroffen hat.

**Nicht alles geht über die Werkzeuge, die schon da sind.** Der Gmail-Connector von Claude findet eine Rechnungsmail sofort, kann den PDF-Anhang aber nicht herunterladen. Dafür braucht es eine eigene Google-Anmeldung. Und eine meiner Cloud-Routinen ist an einem Morgen schlicht nicht gelaufen, weil mein Claude-Kontingent aufgebraucht war. Für eine Buchhaltung ist das verkraftbar, für etwas Zeitkritisches wäre es das nicht.

## Was nehme ich mit?

1. **Die Oberfläche ist das Gespräch.** Ich habe in vier Tagen keine einzige Maske gebaut und vermisse keine. Was ich gebaut habe, sind Regeln, wann Claude nachfragen muss.
2. **Code dort, wo es stimmen muss.** Rechnen, Normen, Prüfen gehören in ein Programm mit Tests, alles Unscharfe zu Claude. Diese Grenze sauber zu ziehen, war die eigentliche Arbeit.
3. **Erst lesen, was die Leute stört.** Die 580 Bewertungen haben mir gezeigt, dass ich kein besseres bexio bauen muss, sondern eines ohne Vertrag, ohne Hotline und ohne Datenbindung.

Ich würde nicht darauf wetten, dass buechli bexio ersetzt. Ich würde aber darauf wetten, dass in zwei Jahren viele Kleinfirmen ihre Buchhaltung so führen: als Text, mit einem Assistenten, der fragt, bevor er etwas tut, und ohne Software, die man jedes Jahr teurer abonniert.

## So probierst du es aus

Du brauchst [Claude Code](https://claude.com/claude-code) mit einem Claude-Abo. Dort gibst du zwei Zeilen ein:

```
/plugin marketplace add plotti/buechli
/plugin install buechli@buechli
```

Dann in einem leeren Ordner: „Richte mir eine Buchhaltung für meine GmbH ein." Den Rest installiert Claude selbst. Eine bestehende Excel- oder LibreOffice-Buchhaltung kann es übernehmen, Gmail-Anbindung und Telegram-Bot richtet es auf Wunsch mit dir ein.

- **Code und Anleitung:** [github.com/plotti/buechli](https://github.com/plotti/buechli)
- **Überblick mit Beispielen:** [plotti.github.io/buechli](https://plotti.github.io/buechli/)

Ich freue mich auf eure Erfahrungen, Fragen und Pull Requests. Wer hängen bleibt, eröffnet am besten ein Issue auf GitHub, dann sehen es auch die Nächsten.
