Die iPhone-App *VocTrain* lernt mit den Stapeln, die die Mac-App anlegt. Sie fragt mit
aufgedeckter Antwort ab: Man sieht die Frage, deckt die Antwort auf und bewertet sich
selbst. Karten anlegen, bearbeiten oder löschen kann sie nicht, auch keine Lernoptionen
ändern; das bleibt dem Mac.

Code: [`VocTrain/`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/tree/main/VocTrain), darin [`StartScreen`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/VocTrain/Views/StartScreen.swift), [`DeckView`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/VocTrain/Views/DeckView.swift), [`StudyView`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/VocTrain/Session/StudyView.swift), [`StudyModel`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/VocTrain/Session/StudyModel.swift) und
[`StudySummaryView`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/VocTrain/Session/StudySummaryView.swift). Den Stapel liest dasselbe [`VocabularyDocument`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Shared/Document/VocabularyDocument.swift) wie auf dem Mac.

## Einen Stapel öffnen

Die App startet direkt im Stapel, der zuletzt offen war. Der Pfeil oben links schließt
ihn und führt zum Startbildschirm.

Der Startbildschirm listet die Stapel, die die App schon geöffnet hat, nach Namen.
Antippen öffnet einen Stapel. Nach links wischen und **Aus der Liste entfernen** nimmt
ihn aus der Liste; die Datei bleibt, wo sie ist. Einen Stapel, den die App noch nicht
kennt, öffnet **+** oben rechts mit der Dateiauswahl von iOS, etwa aus iCloud Drive, wo
die Mac-App ihn gesichert hat. Danach steht er ebenfalls in der Liste, wie ein Stapel,
den man in der Dateien-App antippt. Ist die Liste leer, öffnet **Stapel öffnen …** die
Dateiauswahl. Einen gelöschten Stapel vergisst die App von selbst; einen neuen, leeren
Stapel legt sie nicht an, das bleibt dem Mac.

Die App arbeitet direkt mit der Datei, ohne Kopie; Abfragen auf dem iPhone landen so im
selben Stapel wie die auf dem Mac (siehe
[Mac und iPhone über iCloud Drive](Mac-und-iPhone-über-iCloud-Drive)).

Code: [`KnownDecks`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/VocTrain/App/KnownDecks.swift) merkt sich die Stapel als Lesezeichen, damit der Zugriff auf
Dateien außerhalb der App einen Neustart übersteht.

## Die Übersicht

Ein geöffneter Stapel zeigt:

- **Karten**: wie viele Karten der Stapel hat.
- **Jetzt fällig**: wie viele davon jetzt fällig sind.
- **Ausgesetzt**: wie viele Karten ausgesetzt sind, nur wenn es welche gibt (siehe
  [Eine Karte aussetzen](#eine-karte-aussetzen)).
- **Nächste Fälligkeit**: wann die nächste Karte fällig wird, nur wenn gerade keine
  fällig ist. Ausgesetzte Karten zählen dabei nicht.

Darunter startet **Lernen (n)** eine Lernsitzung. Ohne fällige Karten, oder wenn sich die
Datei nicht schreiben lässt, ist der Knopf ausgegraut.

<p align="center"><img src="images/iphone-uebersicht.png" alt="Übersicht eines Stapels auf dem iPhone" width="260"></p>

Die Bilder zeigen die App mit englischer Systemsprache.

## Eine Karte abfragen

Die Lernsitzung füllt den ganzen Bildschirm. Welche Karten sie abfragt und in welcher
Reihenfolge, ist dasselbe wie auf dem Mac (siehe [Sitzung](Sitzung)).

1. Die App zeigt die Frage, darunter den Hinweis, falls die Karte einen hat.
2. **Antwort zeigen**, oder ein Tippen irgendwo auf die Karte, deckt die Antwort auf.
3. Man bewertet sich selbst. Unten stehen groß „Nochmal“ und „Gut“, darüber klein
   „Schwer“ und „Leicht“.

<p align="center"><img src="images/iphone-frage.png" alt="Karte im Hochformat mit der Frage" width="260"> <img src="images/iphone-antwort.png" alt="Karte im Hochformat mit aufgedeckter Antwort" width="260"></p>

Hält man das iPhone quer, nimmt die Karte die ganze Breite ein. Die Trennlinie steht
dann fest etwas über der Mitte, die Frage darüber, die Antwort darunter; ein langer Text
wird kleiner. Die Knöpfe stehen in einer Reihe darunter: „Nochmal“, „Schwer“, der
Fortschritt, „Leicht“, „Gut“. Vor dem Aufdecken steht an der Stelle von „Gut“
**Zeigen**.

<p align="center"><img src="images/iphone-quer-frage.png" alt="Karte im Querformat mit der Frage" width="520"></p>

<p align="center"><img src="images/iphone-quer-antwort.png" alt="Karte im Querformat mit aufgedeckter Antwort" width="520"></p>

Die App schlägt keine Bewertung vor, denn es gibt keine Eingabe, die sie prüfen könnte.
„Gut“ ist die Bewertung für eine Karte, die man wusste; „Leicht“ bringt eine lernende
Karte sofort in die Wiederholungsphase (siehe [Planung](Planung#lernschritte)).

## Aufgedeckte Abfragen zählen weniger

Jede Abfrage auf dem iPhone steht als aufgedeckte Abfrage im Verlauf. Wird die Karte
gewusst, bringt sie nur ein Drittel des Stabilitätsgewinns einer getippten Abfrage;
„Nochmal“ zählt voll. Die Abstände wachsen also langsamer als beim Lernen auf dem Mac.
Warum, steht unter [Planung](Planung#aufgedeckte-abfragen).

## Eine Karte aussetzen

Will man eine Karte vorerst nicht mehr lernen, setzt **Karte aussetzen** im Menü „Mehr“
(⋯ oben rechts, nach „Widerrufen“) sie aus, und die nächste Karte kommt. Der Befehl
steht im Menü, damit ein versehentliches Tippen keine Karte aussetzt. Keine Lernsitzung
fragt die Karte mehr ab, auch nicht auf dem Mac, bis man sie dort in der Kartenliste
wieder aufnimmt (siehe
[Stapel und Karten](Stapel-und-Karten#karten-aussetzen)); auf dem iPhone geht das nicht.
Ihr Lernstand bleibt derweil, wie er war.

## Widerrufen und aufhören

Oben, im Querformat in der Knopfreihe, zeigt die App, wie viele Karten der Sitzung
erledigt sind.

- **Widerrufen**, der erste Eintrag im Menü „Mehr“ (⋯ oben rechts), nimmt die letzte
  Abfrage oder das letzte Aussetzen zurück, samt Position in der Sitzung. Es reicht nur
  bis zum ersten Schritt der laufenden Sitzung. Am Ende der Sitzung steht das Menü noch
  da, nur mit „Widerrufen“.
- Der Pfeil oben links (**Sitzung beenden**) hört sofort auf, ohne Rückfrage. Die
  bisherigen Abfragen bleiben, nicht abgeschlossene Karten bleiben fällig. Ein
  Abschließen der angefangenen Karten wie auf dem Mac gibt es nicht.

<p align="center"><img src="images/iphone-menue.png" alt="Geöffnetes Menü „Mehr“ mit „Widerrufen“ und „Karte aussetzen“" width="260"></p>

## Am Ende der Sitzung

„Sitzung abgeschlossen“ zeigt Karten, Abfragen, den Anteil „Gewusst“, Fehler, die
ausgesetzten Karten, falls es welche gab, und die Zeit. **Weiterlernen (n fällig)**
startet eine neue Lernsitzung mit den Karten, die noch fällig sind; **Fertig** führt
zurück zur Übersicht. Fehler üben lässt sich nur auf dem Mac.

## Hintergrund und Änderungen vom Mac

Geht die App in den Hintergrund, sichert sie eine ausstehende Änderung und lässt die
Datei los, damit sie andere Programme nicht aufhält, die gerade auf sie zugreifen wollen.
Kommt sie zurück, hört sie wieder auf Änderungen und führt die Fassungen zusammen, die
inzwischen gekommen sind.

Ändert der Mac den Stapel, liest das iPhone ihn neu und führt ihn in den offenen Stapel
zusammen; eine laufende Sitzung geht weiter. Die Abfragen vom Mac sind dann da, und eine
Karte, die der Mac gelöscht oder ausgesetzt hat, kommt nicht mehr. Abfragen vom iPhone,
die der Datei noch fehlen, bleiben und kommen beim nächsten Sichern hinein. „Widerrufen“
nimmt danach nur zurück, was nach dem Abgleich kam. Ließ sich eine Fassung nicht
zusammenführen, steht das oben in der Übersicht; „Ausblenden“ entfernt die Meldung (siehe
[Zusammenführen](Zusammenführen)).

Code: [`OpenDeck`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/VocTrain/Document/OpenDeck.swift), [`DeckFileDocument`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/VocTrain/Document/DeckFileDocument.swift), [`VersionMerger`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Shared/Document/VersionMerger.swift) in [`Shared/Document/`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/tree/main/Shared/Document).
