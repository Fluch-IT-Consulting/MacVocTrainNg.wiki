Die Mac-App zeigt zu jedem Stapel eine Statistik: einige Kennzahlen, den Fortschritt nach
Reifegrad und die kommenden Abfragen der nächsten 30 Tage. Man öffnet sie über den
Umschalter „Karten | Statistik“ in der Symbolleiste oder mit ⌘2 im Menü „Lernen“; ⌘1 führt
zurück zur Kartenliste. Die iPhone-App hat keine Statistik.

<p align="center"><img src="images/mac-statistik.png" alt="Statistik eines Stapels mit Kennzahlen und dem Diagramm „Fortschritt“"></p>

Code: [`DeckStatistics`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Packages/VocabCore/Sources/VocabCore/Statistics/DeckStatistics.swift), [`StabilityBins`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Packages/VocabCore/Sources/VocabCore/Statistics/StabilityBins.swift), [`MaturityCategory`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Packages/VocabCore/Sources/VocabCore/Statistics/StabilityBins.swift) und [`DailySnapshot`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Packages/VocabCore/Sources/VocabCore/Statistics/StabilityBins.swift) in
[`Packages/VocabCore/Sources/VocabCore/Statistics/`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/tree/main/Packages/VocabCore/Sources/VocabCore/Statistics); die Ansicht in
[`MacVocTrainNg/Views/StatisticsView.swift`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/MacVocTrainNg/Views/StatisticsView.swift) und
[`MacVocTrainNg/ViewModels/StatisticsFigures.swift`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/MacVocTrainNg/ViewModels/StatisticsFigures.swift), Namen und Farben in
[`Shared/Support/Presentation.swift`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Shared/Support/Presentation.swift).

## Reifegrad

Der Reifegrad sagt, wie gut eine Karte sitzt. Er folgt aus ihrer Stabilität (siehe
[FSRS-6](FSRS-6#drei-größen)), also aus der Zahl der Tage, bis die Abrufwahrscheinlichkeit
auf 90 % fällt:

| Reifegrad | Karten |
|---|---|
| Neu | noch nie gelernt |
| Unsicher | lernend oder erneut lernen, oder Stabilität unter 4 Tagen |
| Jung | 4 bis 16 Tage |
| Gefestigt | 16 bis 64 Tage |
| Sicher | 64 bis 256 Tage |
| Gemeistert | ab 256 Tagen |

Eine Karte, die lernt oder erneut lernt, ist immer „Unsicher“, egal wie hoch ihre
Stabilität ist. Erst in der Wiederholungsphase zählt die Stabilität. Eine ausgesetzte
Karte behält ihren Reifegrad und zählt mit ihm im Fortschritt.

Den Reifegrad zeigen außer der Statistik die Spalte „Reifegrad“ der Kartenliste, die
„Details“ einer Karte und der Export mit „Mit Lernstand“. Die Spalte sortiert nach den
feineren Stufen darunter (siehe [Tagesstände](#tagesstände)), also innerhalb eines
Reifegrads grob nach der Stabilität.

Die Farben sind eine Rampe in einem einzigen Blauton: je höher der Reifegrad, desto
kräftiger. Neue Karten sind grau, außerhalb der Rampe. Die Rampe ist für Farbsehschwächen
geprüft, im hellen wie im dunklen Erscheinungsbild.

## Kennzahlen

Oben stehen fünf Kacheln, mit ausgesetzten Karten sechs:

- **Karten**: alle Karten des Stapels.
- **Jetzt fällig**: was die nächste Lernsitzung abfragen kann (siehe
  [Sitzung](Sitzung#welche-karten-eine-lernsitzung-abfragt)).
- **Neu**: Karten, die noch nie gelernt wurden.
- **Ausgesetzt**: Karten, die keine Lernsitzung abfragt, bis man sie wieder aufnimmt
  (siehe [Stapel und Karten](Stapel-und-Karten#karten-aussetzen)); nur, wenn es welche
  gibt.
- **Abrufwahrscheinlichkeit**: der Durchschnitt über die Karten in der Wiederholungsphase,
  jetzt gerade. Ausgesetzte Karten zählen nicht, denn auf ihre sinkende
  Abrufwahrscheinlichkeit folgt keine Abfrage. Ohne solche Karten steht dort „–“.
- **Heute abgefragt**: die Abfragen des heutigen Lerntags, darunter der Anteil „gewusst“.
  Üben zählt nicht mit, es schreibt nichts in den Verlauf.

Die Ansicht rechnet jede Minute neu, weil Karten mit der Zeit fällig werden und die
Abrufwahrscheinlichkeit sinkt.

## Fortschritt

Das Diagramm „Fortschritt“ zeigt, wie sich die Karten über die Zeit gefestigt haben: je
Zeitpunkt ein Balken, gestapelt nach Reifegrad, der sicherste unten. Der Umschalter wählt
„Tage“, „Wochen“ oder „Monate“.

- **Tage**: ein Balken je Lerntag, zu sehen sind 60 Tage, höchstens ein Jahr zurück.
- **Wochen**: der Stand am letzten Tag jeder Woche, zu sehen sind 52 Wochen, höchstens
  fünf Jahre zurück. Die Woche beginnt mit dem ersten Wochentag der Systemeinstellungen.
- **Monate**: der Stand am letzten Tag jedes Monats, zu sehen sind 36 Monate, ohne Grenze
  zurück.

Der letzte Balken zeigt immer den heutigen Stand, auch bei Wochen und Monaten. Ältere
Zeitpunkte erreicht man durch seitliches Scrollen. Fährt man mit dem Zeiger über einen
Balken, nennt er die Zahl der Karten je Reifegrad und gesamt.

Ein Tag ohne Änderung am Stapel wiederholt den Stand davor. Vor dem ersten Tagesstand gibt
es keine Balken; hat der Stapel noch gar keinen, steht dort „Noch kein Fortschritt“.

## Tagesstände

Der Fortschritt eines Stapels ist eine Folge von Tagesständen, gespeichert in der Datei
des Stapels. Ein Tagesstand hält fest, wie viele Karten am Ende eines Lerntags wie stabil
waren.

- **Wann**: Jede Änderung an den Karten schreibt den Tagesstand ihres Lerntags neu, also
  jede Abfrage, jedes Anlegen, Bearbeiten, Löschen und Zurücksetzen, jeder Import und
  jedes Zusammenführen. Weil spätere Änderungen desselben Tags ihn überschreiben, zeigt er
  den Stand am Ende des Tags. Lernoptionen allein schreiben keinen Tagesstand.
- **Rückgängig**: ⌘Z schreibt den Tagesstand des aktuellen Tags neu und stellt keinen
  alten wieder her. Nimmt man am nächsten Morgen eine Abfrage vom Vorabend zurück, bleibt
  der Stand des Vorabends, wie er war: Am Ende jenes Tags galt die Abfrage noch.
- **Uhr**: Geht die Uhr zurück, auf einen Tag vor dem letzten Tagesstand, schreibt die App
  keinen Tagesstand, statt die Reihenfolge zu ändern.

Gespeichert werden nicht die Reifegrade, sondern zwölf feinere Stufen, deren Breite sich
von Stufe zu Stufe verdoppelt:

| Stufe | Karten |
|---|---|
| 0 | neu |
| 1 | lernend oder erneut lernen, oder Stabilität unter 1 Tag |
| 2 bis 10 | Stabilität 1–2, 2–4, 4–8, … bis 256–512 Tage |
| 11 | ab 512 Tagen |

Der Reifegrad fasst je zwei Stufen zusammen (Unsicher die Stufen 1 bis 3). So lassen sich
die Grenzen der Anzeige später ändern, ohne gespeicherte Tagesstände umzurechnen.

Beim Zusammenführen zweier Fassungen vereinigt die App die
Tagesstände beider (siehe [Zusammenführen](Zusammenführen#fortschritt)). Auch die Abfragen
auf dem iPhone landen so im Fortschritt, den der Mac zeigt.

## Kommende Abfragen

Das Diagramm „Kommende Abfragen“ zeigt für jeden der nächsten 30 Lerntage, wie viele
Karten fällig werden.

- Gezählt werden Karten in der Wiederholungsphase am Tag ihrer Fälligkeit.
- Der erste Balken, „Heute (inkl. überfällige)“, enthält dazu alle überfälligen Karten und
  alle, die lernen oder erneut lernen.
- Neue Karten zählen nicht mit, auch wenn sie fällig sind, ausgesetzte Karten gar nicht.

Die Vorschau rechnet mit den heutigen Fälligkeiten. Jede Abfrage verschiebt sie, und eine
Lernsitzung nimmt höchstens so viele Karten, wie die Lernoptionen erlauben.

## Auf dem iPhone

Die iPhone-App zeigt zu einem Stapel nur die Zahl der Karten, „Jetzt fällig“, die
ausgesetzten Karten, falls es welche gibt, und, wenn keine Karte fällig ist, die „Nächste
Fälligkeit“. Statistik und Reifegrad gibt es dort nicht.
