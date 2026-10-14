Auf dem Mac lernt man mit getippter Eingabe: Die App zeigt die Frage, man tippt die
Antwort, und die App prüft sie und schlägt eine Bewertung vor. Die Sitzung übernimmt
dabei das ganze Fenster des Stapels. Alles geht mit der Tastatur.

Code: [`SessionView`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/MacVocTrainNg/Views/Session/SessionView.swift) und [`SessionSummaryView`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/MacVocTrainNg/Views/Session/SessionSummaryView.swift) in [`MacVocTrainNg/Views/Session/`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/tree/main/MacVocTrainNg/Views/Session),
[`SessionViewModel`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/MacVocTrainNg/ViewModels/SessionViewModel.swift) in [`MacVocTrainNg/ViewModels/`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/tree/main/MacVocTrainNg/ViewModels),
[`CardEditSheet`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/MacVocTrainNg/Views/CardEditSheet.swift).

## Eine Lernsitzung starten

- **Knopf „Lernen“** in der Symbolleiste; er zeigt, wie viele Karten fällig sind, etwa
  „Lernen (12)“.
- **Lernen > Sitzung starten** oder **⌘L**.

Ohne fällige Karten ist beides ausgegraut. Welche Karten die Sitzung abfragt und in
welcher Reihenfolge, steht unter [Sitzung](Sitzung). Während einer Sitzung sind ⌘1, ⌘2,
die Lernoptionen und der Import von Karten gesperrt.

## Eine Karte abfragen

1. Die App zeigt die Frage, darunter den Hinweis, falls die Karte einen hat.
2. Man tippt die Antwort ins Feld „Eingabe“ und drückt ↩. Eine leere Eingabe zählt als
   „weiß ich nicht“.
3. Die App prüft die Eingabe (siehe [Eingabeprüfung](Eingabeprüfung)) und zeigt das
   Prüfergebnis: Richtig, Unvollständig, „Fast – achte auf die Schreibweise“, Falsch
   oder „Keine Eingabe“.
4. Außer bei „Richtig“ steht die Antwort der Karte darunter. Bei „fast richtig“ sind die
   Stellen markiert, an denen die Eingabe abweicht.
5. Man bewertet die Abfrage, und die nächste Karte kommt.

Ist die Eingabe richtig, bekommt die Karte sofort „Gut“, und die nächste kommt ohne
Zwischenschritt. Wer auch dann selbst bewerten will, etwa mit „Leicht“, schaltet in den
Einstellungen „Automatisch weiter, wenn die Eingabe richtig ist“ aus (siehe
[Stapel und Karten](Stapel-und-Karten#einstellungen)).

Unter der Karte steht, wo sie gerade steht: „Neue Karte“, „Lernend“, „Erneut lernen“
oder „Wiederholungsphase“ mit ihrer Stabilität.

<p align="center"><img src="images/mac-lernen-frage.png" alt="Lernsitzung auf dem Mac mit Frage und halb getippter Antwort"></p>

## Bewerten

Nach der Prüfung stehen die vier Bewertungen als Knöpfe da:

| Taste | Bewertung |
|---|---|
| 1 | Nochmal |
| 2 | Schwer |
| 3 | Gut |
| 4 | Leicht |
| ↩ | die vorgeschlagene Bewertung |

Die vorgeschlagene Bewertung ist umrandet und trägt den Zusatz „oder ↩“. Welche das ist,
hängt vom Prüfergebnis ab (siehe
[Eingabeprüfung](Eingabeprüfung#die-vier-prüfergebnisse)). Wer sich sicher ist, dass
„fast richtig“ nur ein Vertipper war, drückt 3 statt ↩. Was die Bewertung mit der Karte
macht, steht unter [Planung](Planung).

<p align="center"><img src="images/mac-lernen-falsch.png" alt="Prüfergebnis „Falsch“ mit der Antwort und den vier Bewertungsknöpfen, „Nochmal“ vorgeschlagen"></p>

## Widerrufen

Unter der Karte steht die vorige Abfrage: Frage, Antwort und Bewertung. **⌘Z** nimmt sie
zurück, samt Position in der Sitzung; die Karte kommt dann noch einmal. Mehrmals ⌘Z geht
weiter zurück. Bewertet man gleich, ergibt sich derselbe Abstand (siehe
[Planung](Planung#streuung)).

## Eine Karte korrigieren

Fällt bei der Abfrage ein Fehler auf der Karte auf, öffnet **„Karte bearbeiten …“** oben
im Fenster oder **⌘E** dasselbe Blatt wie in der Kartenliste (siehe
[Stapel und Karten](Stapel-und-Karten#karten-ansehen-und-bearbeiten)), für die gerade
abgefragte Karte. Nach „Sichern“ oder „Abbrechen“ geht die Sitzung weiter.

- **Solange die Frage gestellt ist**, zeigt das Blatt nur Frage und Hinweis. Die Antwort
  bleibt verborgen und unverändert; auch der Hinweis auf eine Karte mit derselben Frage
  nennt deren Antwort nicht. Was schon im Feld „Eingabe“ steht, bleibt stehen.
- **Steht die Antwort schon da**, lässt sich auch sie ändern. Nach dem Sichern prüft die
  App die Eingabe gegen die korrigierte Karte, und die vorgeschlagene Bewertung passt
  sich an: War nur die Antwort der Karte falsch, wird aus „Nochmal“ etwa „Gut“. Bewertet
  wird danach wie sonst, auch mit „Automatisch weiter“.

Das Korrigieren ist ein eigener Schritt für ⌘Z: Gleich danach nimmt ⌘Z die Änderung der
Karte zurück, erst das nächste ⌘Z die Abfrage davor. Auf dem iPhone werden Karten nicht
bearbeitet.

## Eine Karte aussetzen

Will man eine Karte vorerst nicht mehr lernen, setzt **„Karte aussetzen“** sie aus, und
die nächste Karte kommt. Der Befehl steht oben im Fenster im Menü hinter dem Pfeil von
„Karte bearbeiten …“; ein Klick auf den Knopf selbst bearbeitet die Karte. Keine
Lernsitzung fragt sie mehr ab, bis man sie in der Kartenliste oder in den Details wieder
aufnimmt (siehe [Stapel und Karten](Stapel-und-Karten#karten-aussetzen)). Ihr Lernstand
bleibt derweil, wie er war.

<p align="center"><img src="images/mac-lernen-menue.png" alt="Geöffnetes Menü am Pfeil von „Karte bearbeiten …“ mit „Karte aussetzen“"></p>

Unter der Karte steht sie dann als vorige Abfrage, mit „Ausgesetzt“ statt einer
Bewertung. ⌘Z nimmt das Aussetzen zurück, samt Position in der Sitzung; die Karte ist
dann wieder dran.

## Aufhören

Oben im Fenster zeigt ein Balken, wie viele Karten erledigt sind, daneben die Zahl der
Fehler. „Sitzung beenden“ oder **Esc** fragt, wie es weitergeht:

- **Angefangene Karten abschließen**: Die Sitzung nimmt keine neuen Karten mehr dazu und
  fragt nur die schon gezeigten weiter ab, bis sie in der Wiederholungsphase sind. Den
  Knopf gibt es nur, wenn schon Karten angefangen sind.
- **Jetzt beenden**: Die Sitzung hört sofort auf. Die bisherigen Abfragen bleiben,
  nicht abgeschlossene Karten bleiben fällig.
- **Weiter**: zurück zur Sitzung.

Mehr dazu unter [Sitzung](Sitzung#aufhören).

## Am Ende der Sitzung

Sind alle Karten erledigt, zeigt die App „Sitzung abgeschlossen“ mit den Zahlen der
Sitzung: Karten, Abfragen, der Anteil „Gewusst“, Fehler, die ausgesetzten Karten, falls
es welche gab, und die Zeit. Darunter:

- **Fehler üben (n)**: fragt die Fehler der Sitzung noch einmal ab, ohne den Lernstand
  zu ändern (siehe [Sitzung](Sitzung#fehler-und-üben)); ausgesetzte Karten nicht. Oben
  steht dann „Üben“, am Ende „Übung abgeschlossen“. Auch beim Üben nimmt ⌘Z die letzte
  Abfrage zurück.
- **Weiterlernen (n fällig)**: startet eine neue Lernsitzung mit den Karten, die noch
  fällig sind, etwa wenn die Sitzung durch „Karten pro Sitzung“ begrenzt war.
- **Fertig** oder ↩: zurück zur Kartenliste.

<p align="center"><img src="images/mac-lernen-ende.png" alt="„Sitzung abgeschlossen“ mit den Zahlen der Sitzung"></p>

## Wenn sich der Stapel ändert

Ändert ein anderes Gerät die Datei, liest der Mac den Stapel neu, und eine laufende
Sitzung endet. Abfragen der Sitzung, die der neuen Datei fehlen, führt die App
zusammen und meldet dann „Die Lernsitzung wurde beendet“ (siehe
[Mac und iPhone über iCloud Drive](Mac-und-iPhone-über-iCloud-Drive)).
