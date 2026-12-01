---
title: "Buchhaltung mit Claude: 214 Buchungen, zwei Postfächer und ein langer Montag"
description: "Die Buchhaltung 2025 unserer kleinen Firma lag im November 2026 noch halbfertig in einer LibreOffice-Tabelle. An einem Montag habe ich sie mit Claude aufgeräumt: Belege in zwei Postfächern gesucht, Beträge abgeglichen, Fehler gefunden und einen Ordner für meinen Geschäftspartner gebaut. Ein Erfahrungsbericht, mit dem, was gut lief, und dem, was ich weiterhin selbst entscheiden muss."
pubDate: 2026-11-24
readTime: 11
category: "KI Tools"
tags: ["Claude", "Buchhaltung", "KMU", "LibreOffice", "Automatisierung"]
cover: "../../assets/blog/buchhaltung-mit-claude-cover.png"
draft: true
---

**Stand:** November 2026 · **Autor:** Thomas Ebermann · **Lesedauer:** ca. 11 Minuten

Mein Geschäftspartner und ich haben eine kleine Firma, mit der wir Kindern und Erwachsenen verrückte Gokarts vermieten. Das machen wir ab und zu für Schulen, Vereine und Firmen, weil wir Spass an der Sache haben. Die Buchhaltung 2025 dieser Firma lag im November 2026 immer noch halbfertig in einer LibreOffice-Tabelle. Die Buchungen aus Bankkonto und Kreditkarte waren erfasst. Aber zu fast keiner gab es einen abgelegten Beleg, und ein guter Teil der Ausgaben stand auf einem Sammelkonto mit meinem Namen drauf. Wer eine Mini-GmbH nebenher führt, kennt das vermutlich.

Bisher lief das so, und so läuft es vermutlich in vielen kleinen Firmen. Ich öffne den Kontoauszug und die Kartenabrechnung und gehe Zeile für Zeile durch. Zu jeder Zeile suche ich die Rechnung: im Postfach, wenn ich Glück habe, sonst im Kundenkonto beim Händler oder im Stapel mit den Kassenzetteln. Dann vergleiche ich den Betrag, benenne die Datei um, lege sie in einen Ordner und trage in der Tabelle ein, auf welches Konto die Buchung gehört. Bei einer Zahlung in Dollar stimmt der Betrag nie auf den Rappen, also rechne ich nach. Das mal zweihundert, und das Wochenende ist weg.

Es gibt Software, die einen Teil davon übernimmt. [bexio](https://www.bexio.com/de-CH/pakete-preise-2026) liest Belege per KI aus, allerdings erst ab dem Paket Advanced: regulär 52 Franken im Monat bei monatlicher Zahlung, 50 Scans inklusive. [GetMyInvoices](https://sparkreceipt.com/de-de/alternativen/getmyinvoices/) holt Rechnungen automatisch aus über 10'000 Portalen und Postfächern, laut einem Vergleich ab 19 Euro im Monat für 20 Belege. Je nach Werkzeug sind das ein paar hundert Franken im Jahr, dazu kommt das Einrichten. Diese Tools sind dafür gebaut, laufend mitzulaufen. Mein Problem war ein anderes: ein ganzes Jahr nachholen, in einer bestehenden Tabelle, ohne das System zu wechseln.

![Kostenvergleich für ein Jahr: Buchhaltungs-Abo mit KI-Belegerfassung CHF 624, Dienst zum Einsammeln von Rechnungen 228 Euro, Claude ohne zusätzliche Kosten](../../assets/blog/buchhaltung-mit-claude-kostenvergleich.png)

An einem Montagnachmittag habe ich mich hingesetzt und es mit Claude gemacht. Kurz nach ein Uhr nachts lag ein Ordner in der Dropbox, mit dem mein Geschäftspartner weiterarbeiten kann: die Buchhaltung, 74 Belege als PDF, die Kontoauszüge und eine Liste der offenen Punkte.

Vorweg, damit keine falschen Erwartungen entstehen: Claude hat mir sehr viel Sucharbeit abgenommen und in unserer Buchhaltung Fehler gefunden, die mir beim Erfassen nicht aufgefallen waren. Und die Entscheidungen, auf die es ankommt, musste ich treffen.

## 1. Das Setup: ein Ordner, zwei Postfächer, ein Browser

Claude hat genau drei Dinge von mir bekommen.

Erstens einen Ordner auf meinem Mac. Darin lagen die LibreOffice-Tabelle mit der Buchungsliste, die Exporte von Geschäftskonto und Geschäftskarte und ein ZIP mit den Monatsauszügen. Auf den Rest des Rechners hatte es keinen Zugriff.

Mehr ist unsere Buchhaltung nicht: eine einzige Tabelle in einem kostenlosen Programm. Ein Buchhaltungsprogramm braucht es dafür nicht, und nicht einmal Microsoft Excel.

Zweitens mein Gmail, und zwar nacheinander: zuerst das Geschäftspostfach, dann mein privates. Der Connector hängt immer an einem Konto, ich musste dazwischen umhängen.

Drittens meinen Chrome-Browser, in dem ich bei AliExpress eingeloggt war. Dort hat Claude die Bestellliste ausgelesen und die Bestellungen den Kartenbelastungen zugeordnet.

Was Claude nicht hatte: Papierbelege, das TWINT-Portal und mein E-Banking. Passwörter gibt es grundsätzlich nicht selbst ein, und das finde ich richtig so.

Interessant war, wie es an der Tabelle arbeitet. Jede Änderung läuft gleich ab: Kopie ziehen, per Python-Skript ändern, mit LibreOffice neu durchrechnen, prüfen, erst dann zurückschreiben. Geprüft wird, ob Soll und Haben weiterhin aufgehen, ob die wichtigsten Saldi stimmen und ob jede Zelle, die nicht angefasst werden sollte, noch denselben Wert hat. Allein die Buchungsliste hat gut 55'000 gefüllte Zellen, die meisten davon Formeln.

Das klingt übertrieben. Es hat sich aber gelohnt: LibreOffice hat beim Speichern mehrmals die Links zu den Belegen umgeschrieben, und die Prüfung hat es jedes Mal gemerkt. Einmal hatte ich die Datei noch in LibreOffice offen. Claude hat das an der Sperrdatei gesehen, nichts überschrieben und mich gebeten, sie zu schliessen.

## 2. Belege suchen: 214 Buchungen, zwei Postfächer

Der Auftrag war simpel: Für jede Zeile der Buchungsliste den Beleg finden, speichern, sinnvoll benennen und in der Tabelle verlinken.

So sieht ein Ausschnitt dieser Liste aus, hier ein paar Kartenzahlungen vom Frühling. Die Spalte „Beleg Nr.“ war am Anfang leer. Jetzt steht dort bei jeder belegten Buchung die Nummer des Belegs.

![Ausschnitt aus der Buchungsliste: 16 Kartenzahlungen von März und April 2025 mit Datum, Text, Betrag, Belegnummer und Konten, ein Teil des Textes geschwärzt](../../assets/blog/buchhaltung-mit-claude-buchungsliste.png)

Claude ist die Liste Zeile für Zeile durchgegangen, hat nach Händler, Datum und Betrag in den Mails gesucht, den PDF-Anhang geöffnet und den Betrag mit der Buchung verglichen. Bei Zahlungen in Euro oder Dollar gegen den Fremdwährungsbetrag der Kartenbelastung. Erst wenn das passte, galt der Beleg als gefunden. Jeder Beleg bekommt eine eindeutige Nummer mit Stichwort, zum Beispiel `K_19_ALIEXPRESS.pdf`: K steht für Kreditor, D für Debitor. Dieselbe Nummer steht in der Buchungsliste. Zuerst hatte Claude dort Links auf die PDFs gesetzt. Die Nummern sind robuster: Sie überleben jedes Umbenennen und Verschieben und passen auch auf einen Papierbeleg.

![Ablauf der Belegsuche in sechs Schritten mit einer Entscheidung: Zeile aus der Buchungsliste, Mails durchsuchen und PDF öffnen, Betrag prüfen, Beleg speichern und verlinken oder auf die Liste der offenen Posten, danach Tabelle neu rechnen und prüfen](../../assets/blog/buchhaltung-mit-claude-ablauf-belegsuche.png)

Was beim ersten Durchgang nicht passt, landet auf einer Liste bei mir. Mit meinem Beleg oder meinem Entscheid läuft die Zeile dann noch einmal durch.

Ein Beispiel für den Abgleich. Die Kartenabrechnung nennt den Betrag in Euro, gebucht sind 14.71 Franken. Auf der Rechnung steht derselbe Euro-Betrag, in Franken aber 14.01, weil Google und die Kartenfirma mit verschiedenen Kursen rechnen. Verglichen wird deshalb der Euro-Betrag.

![Oben die Zeile aus der Kartenabrechnung mit EUR 14.92, unten die geschwärzte Google-Rechnung mit derselben Summe](../../assets/blog/buchhaltung-mit-claude-abgleich-fremdwaehrung.png)

So sah es am Ende aus:

| Ergebnis | Buchungen |
| --- | --- |
| Beleg als PDF gefunden, Betrag geprüft | 70 |
| Betrag steht in der Mail, kein PDF | 11 |
| Kontoauszug genügt (Gebühren, Kartenausgleich) | 54 |
| Nur ein Hinweis, kein formeller Beleg | 20 |
| Kartenzahlung im Laden, vermutlich Papierbeleg | 45 |
| Geschäftsausgabe ohne Quittung | 4 |
| Nirgends gefunden | 10 |
| Total | 214 |

135 von 214 Buchungen waren damit erledigt. Die übrigen 79 sind fast alle von der Sorte, bei der keine KI hilft: Kassenzettel, Auszahlungsreports aus einem Portal, eine Versicherungsrechnung, die in keinem Postfach lag.

## 3. Wo es interessant wurde: Fehler in der Buchhaltung selbst

Belege suchen ist Fleissarbeit. Überrascht hat mich, was beim Abgleichen nebenbei herauskam.

**Eine Doppelbuchung.** Ein Baumarkt-Beleg über 71 Franken war als Auslage meines Partners gebucht. Gleichzeitig gab es am selben Tag eine Kartenzahlung über 71 Franken bei einer Firma, deren Namen ich nicht kannte. Claude hat die beiden zusammengebracht: Die unbekannte Firma betreibt den Baumarkt, bezahlt hatte die Geschäftskarte, und die Gutschrift an meinen Partner war zu viel.

**Das Sammelkonto.** Auf einem Verrechnungskonto mit meinem Namen war über das Jahr alles gelandet, was sich beim Erfassen nicht sofort zuordnen liess, Geschäftliches wie Privates. Claude hat die Posten nach Händler gruppiert und mir die Liste vorgelegt: ein Dutzend AliExpress-Bestellungen, zwölf Monatsrechnungen von Google, zwei Bestellungen bei einem Händler für Elektro-Karts, dazu Abos für Scraper und KI-Werkzeuge.

Ich habe in Stichworten geantwortet, ungefähr so: „1 Firma, 2 Firma, 3 zeig mir die Rechnung“. Bei den Karts reichte ein Satz: Das sind die Kinder-Karts, also gehören sie aufs Anlagekonto und nicht in den Aufwand. Eine Kartenzahlung mit dem Text „MOL*WMD“ sagte mir dagegen nichts, bis die Rechnung dazu auf dem Tisch lag: 100 Plastikkarten von einer Online-Druckerei, unsere Fahrtickets.

Danach wurden 68 Buchungen umgebucht.

**Privat bezahlte Geschäftsausgaben.** Dafür habe ich die Exporte meiner zwei Privatkonten hochgeladen. Abgemacht war, dass Claude daraus nur die Posten herauszieht, die nach Geschäft aussehen. Das waren 41 Kandidaten. Vier davon waren echte Geschäftsausgaben, die in der Buchhaltung noch ganz fehlten.

## 4. Was ich selbst entscheiden musste

Ob ein Einkauf geschäftlich war oder privat, steht in keinem Kontoauszug. Claude hat mir die Entscheidung trotzdem leicht gemacht. Es hat die Zahlungen nach Händler gruppiert und bei jedem Händler die Beträge vorgeschlagen, die nach Firma aussahen: Akkus, USB-Adapter, Verbrauchsmaterial, solche Dinge. Ich musste nur noch Ja oder Nein sagen, und was ich nicht mehr zuordnen konnte, blieb privat.

Das ist praktischer, als es klingt. Genau diese kleinen Posten gehen sonst unter. Jeder einzelne ist zu klein, um ihm nachzugehen, zusammen sind sie aber Aufwand, den die Firma tatsächlich hatte.

## 5. Die Übergabe: ein Ordner, der für sich selbst spricht

Am Schluss wollte ich meinem Partner nicht meinen Arbeitsordner hinstellen. Darin lagen meine privaten Kontoexporte und mehrere Zwischentabellen. Ich habe Claude gebeten, einen Ordner zu bauen, der in sich schlüssig ist und nur enthält, was er braucht.

Herausgekommen ist das:

| Inhalt | Wozu |
| --- | --- |
| Buchhaltung 2025 | Die eine gültige Datei, mit der Belegnummer bei jeder Buchung |
| 74 Belege als PDF | Einheitlich nummeriert: K für Kreditoren, D für Debitoren |
| 12 Kontoauszüge | Monatsauszüge des Geschäftskontos |
| Auszug Geschäftskarte | Nur die Belastungen von 2025 |
| Liesmich | Was im Ordner liegt, was geändert wurde, was offen ist |

Nicht im Ordner: alles Private und alle Arbeitstabellen. Claude hat vor dem Kopieren zusätzlich geprüft, ob in der Buchhaltung selbst private Kontonummern oder Links in mein Postfach stehen. Das hatte ich nicht verlangt, fand ich aber gut.

Das Liesmich ist der Teil, den ich selbst nie geschrieben hätte. Es hält fest, welche Buchungen warum geändert wurden, auch die, die das Konto meines Partners betreffen. Wer in einem Jahr fragt, warum diese Zahl anders ist als im Entwurf, findet dort die Antwort.

## 6. Zugabe: ein Dashboard aus dem Abschluss

Als die Zahlen standen, wollte ich sie auch sehen. Ich habe Claude um ein interaktives Dashboard gebeten, das zeigt, wann wir wofür Geld ausgegeben haben. Zehn Minuten später gab es eines: die Ausgaben pro Monat nach Kategorie und darunter jede Buchung mit einer Zeile zum Zweck, etwa „6 Kindervelohelme“ oder „100 Plastikkarten als Fahrtickets“. Diese Zweckzeilen stammen aus den Belegen, die Claude am Vortag abgelegt hatte.

Für diesen Post gibt es eine anonymisierte Kopie, ohne die Namen von Anlässen und Vermietern und ohne Belege. Im Screenshot sind zusätzlich alle Beträge und die Achsenwerte verpixelt.

![Screenshot der ganzen Seite des anonymisierten Dashboards: Kennzahlen, Ausgaben und Einnahmen pro Monat mit Anmerkungen, die Anlässe, Ausgaben nach Kategorie und Empfänger und der Anfang der Buchungstabelle. Alle Beträge und die Achsenwerte sind verpixelt](../../assets/blog/buchhaltung-mit-claude-dashboard.png)

## 7. Fazit: würde ich es wieder so machen?

Ja, mit einer Einschränkung.

Die Belegsuche gebe ich nie wieder von Hand durch. Zwei Postfächer nach 214 Buchungen absuchen, PDFs öffnen, Beträge vergleichen, Dateien umbenennen, Belegnummern eintragen: Das ist genau die Arbeit, die ich aufschiebe, solange es irgendwie geht. Dasselbe gilt für das Gegenlesen von Kontoauszügen gegen die Buchungen. Die Doppelbuchung war der Zufallsfund eines sehr geduldigen Lesers.

Die Einschränkung: Die Entscheide bleiben bei mir. Privat oder geschäftlich, welches Konto, ob ein Projekt zur Firma gehört. Claude kann mir die Liste so vorlegen, dass ich in fünf Minuten durch bin. Entscheiden kann es nicht, und es hat es auch nicht versucht.

Fertig ist die Buchhaltung übrigens nicht. Es fehlen Papierbelege, Reports aus dem TWINT-Portal und der formelle Teil mit Gesellschafterversammlung und Steuererklärung. Aber es fehlen nur noch Dinge, die ein Mensch holen oder unterschreiben muss. Vor diesem Montag hätte ich nicht einmal sagen können, was fehlt.

Und nächstes Jahr mache ich das nicht erst im November.

## 8. Nachgedanke: Kann man das nicht einfach nachbauen?

Seit diesem Montag geht mir eine Frage nicht mehr aus dem Kopf. [bexio](https://www.bexio.com) wirbt damit, dass die KI Belege ausliest, Buchungen vorschlägt und Bankbewegungen abgleicht. Ziemlich genau das hat Claude an einem Nachmittag in meiner Tabelle gemacht, und niemand hat dafür ein Produkt gebaut. Ich habe nur beschrieben, was ich brauche.

Könnte man die Funktionen von bexio also einfach nachbauen? Für einen Teil glaube ich das inzwischen. Belege auslesen und zuordnen, Buchungen vorschlagen, eine Offerte oder Rechnung erzeugen, Kontakte in einer Liste führen: Das ist Arbeit an Text und Tabellen, und die kann ein Sprachmodell mit Zugriff auf meine Dateien heute schon. Was fehlt, ist die Oberfläche. Die hat mir Claude beim Dashboard in zehn Minuten hingestellt.

Was ich nicht nachbauen könnte, steht auch auf der Liste: die direkte Anbindung an über 65 Banken und eine Swissdec-zertifizierte Lohnbuchhaltung. Nur frage ich mich, wofür ich das brauche. Wir haben ein Geschäftskonto und eine Karte, da reicht ein Export. Löhne zahlen wir keine. Das ist für Firmen gebaut, die Angestellte und mehrere Konten haben. Den Zugang für den Treuhänder zähle ich gar nicht erst dazu. Einen Zugang für den Treuhänder kann man in einer App ohne Probleme einbauen.

Bei der ISO-Zertifizierung habe ich nachgeschaut. Vorgeschrieben ist sie für die meisten Betriebe nicht, das [schreibt bexio selbst](https://www.bexio.com/de-CH/blog/view/iso-27001). Sie ist ein Nachweis für Kunden, die ihre Daten einem Anbieter anvertrauen, und für jeden neuen Anbieter eine teure Hürde. Das Gesetz verlangt von mir etwas anderes: Bücher und Belege müssen so aufbewahrt werden, dass niemand sie unbemerkt ändern kann. Ein Cloud-Ordner gilt dabei als veränderbarer Datenträger, für den es [zusätzliche Massnahmen](https://www.kmu.admin.ch/kmu/de/home/praktisches-wissen/finanzielles/buchhaltung-und-revision/elektronische-aufbewahrung-der-geschaeftsbuecher.html) braucht. Das ist bei mir noch offen.

Einen Haken hat meine Lösung ausserdem: Sie funktioniert nur, solange ich daneben sitze und entscheide.

Trotzdem habe ich das Gefühl, dass sich hier etwas Grundsätzliches verschiebt. Bisher habe ich Software gekauft, weil sie etwas konnte, das ich nicht selbst bauen kann. Jetzt beschreibe ich, was ich brauche, und bekomme es für meinen einen Fall. Für eine Firma mit 214 Buchungen im Jahr reicht das. Ob es für eine mit zwanzig Angestellten reicht, weiss ich nicht. Ich würde aber nicht darauf wetten, dass die Antwort in zwei Jahren noch dieselbe ist.
