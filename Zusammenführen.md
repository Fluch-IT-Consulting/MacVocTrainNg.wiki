Zusammenführen macht aus zwei Fassungen desselben Stapels eine, etwa aus der des Macs und
der des iPhones, nachdem beide geändert haben. Die Abfragen beider Fassungen zählen;
Karten und Lernoptionen kommen aus der Fassung, deren Inhalt zuletzt geändert wurde. Wann
die Apps zusammenführen und was man davon merkt, steht unter [Mac und iPhone über iCloud
Drive](Mac-und-iPhone-über-iCloud-Drive).

Code: [`DeckChange.merging(_:into:calendar:)`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Packages/VocabCore/Sources/VocabCore/Model/DeckMerge.swift) in
[`Packages/VocabCore/Sources/VocabCore/Model/DeckMerge.swift`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Packages/VocabCore/Sources/VocabCore/Model/DeckMerge.swift), das Nachrechnen in
[`Scheduler.replaying(_:of:)`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Packages/VocabCore/Sources/VocabCore/Scheduling/Scheduler.swift) und [`Scheduler.replayingMemory(of:)`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Packages/VocabCore/Sources/VocabCore/Scheduling/Scheduler.swift); ausgelöst von
[`VersionMerger`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Shared/Document/VersionMerger.swift) in [`Shared/Document/`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/tree/main/Shared/Document) und auf dem iPhone von
[`OpenDeck`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/VocTrain/Document/OpenDeck.swift).

## Wann

Der `VersionMerger` lebt so lange wie das Fenster auf dem Mac oder der Stapel auf dem
iPhone. Er führt zusammen:

- **den Stand vor dem Neulesen**, auf dem Mac, wenn die Datei etwas enthält, das ihm
  fehlt. Liest die App die Datei neu, weil ein anderes Gerät sie geändert hat, wären nicht
  gesicherte Änderungen sonst verloren. Enthält die Datei nichts Neues, etwa nach dem
  Zurücksetzen auf eine ältere Version, bleibt sie, wie sie ist. Auf dem iPhone behält der
  offene Stapel sein Dokument: `OpenDeck` führt das neu gelesene Deck hinein, sobald die
  Datei wieder bearbeitbar ist, und eine Lernsitzung läuft weiter.
- **die Fassungen, die iCloud Drive im Konflikt mit der Datei hält.** Erst wenn das
  Ergebnis gesichert ist, markiert er sie als gelöst.

Mehrere Fassungen führt er nacheinander in den Stapel zusammen, als einen Schritt, den ⌘Z
zurücknimmt („Fassungen zusammenführen“). Zusammenführen ist idempotent: Eine Fassung, die
der Stapel schon ganz enthält, ändert nichts.

## Inhalt

Zum Inhalt gehören die Karten mit Frage, Antwort und Hinweis, ihre Reihenfolge und die
Lernoptionen. Jeder Stapel merkt sich, wann sich sein Inhalt zuletzt geändert hat, auf die
Sekunde genau: beim Anlegen, Importieren, Bearbeiten, Löschen und Zurücksetzen von Karten
und beim Ändern der Lernoptionen, auch beim Rückgängigmachen solcher Änderungen. Abfragen
ändern den Inhalt nicht, Aussetzen und Wiederaufnehmen von Karten auch nicht (siehe
[Ausgesetzte Karten](#ausgesetzte-karten)).

Den Inhalt übernimmt das Zusammenführen als Ganzes aus der Fassung mit der jüngeren
Änderung, bei Gleichstand aus dem eigenen Stapel. Daraus folgt:

- Karten, die nur in dieser Fassung stehen, kommen an ihrer Stelle hinzu.
- Karten, die ihr fehlen, fallen mit ihren Abfragen weg. So bleibt eine auf dem Mac
  gelöschte Karte gelöscht, auch wenn das iPhone sie inzwischen abgefragt hat.
- Änderungen am Inhalt der anderen Fassung gehen verloren. Weil nur der Mac den Inhalt
  ändert, betrifft das nur Änderungen an zwei Macs zugleich.

Stapel, die zuletzt eine App-Version ohne diesen Zeitstempel gesichert hat, gelten als
beliebig alt.

## Verlauf

Für jede Karte, die in beiden Fassungen steht, vereinigt das Zusammenführen die beiden
Verläufe.

- Zwei Abfragen gelten als dieselbe, wenn sie in derselben Sekunde mit derselben Bewertung
  stattfanden. Eine Abfrage aus beiden Fassungen zählt so nur einmal. Auf die Sekunde,
  weil die Datei den Verlauf nur sekundengenau speichert.
- Hält eine Fassung eine Abfrage zweimal, bleibt sie zweimal, auch wenn die andere sie nur
  einmal hat.
- Jede Abfrage behält ihre Abfrageart, getippt oder aufgedeckt.

## Lernstand

Der Lernstand der Karte richtet sich danach, welche Fassung welche Abfragen hat:

- **Eine Fassung hat alle Abfragen**: Ihr Lernstand gilt, wie er ist. Bei denselben
  Abfragen in beiden ist es der aus der Fassung mit dem Inhalt. Wurde er mit anderen
  [Parametern](FSRS-6#die-21-gewichte) gerechnet als denen der Lernoptionen, die das
  Zusammenführen übernimmt, rechnet es Stabilität und Schwierigkeit aus dem Verlauf neu;
  Phase und Fälligkeit bleiben, wie bei [neuen Parametern](Planung#neue-parameter). Ohne
  vollständigen Verlauf bleibt der Lernstand, wie er ist.
- **Jede Fassung hat Abfragen, die der anderen fehlen**: Das Zusammenführen spielt den
  vereinigten Verlauf von vorn ab, nach Zeitpunkt geordnet, als hätte der Lernende alle
  Abfragen an einem Gerät gemacht. Daraus entstehen Phase, Lernschritte, Stabilität,
  Schwierigkeit und Fälligkeit neu. Aufgedeckte Abfragen zählen dabei gedämpft (siehe
  [Planung](Planung#aufgedeckte-abfragen)).

Die [Streuung](Planung#streuung) hängt beim Abspielen nur von der Karte und dem Zeitpunkt
der Abfrage ab. Jedes Gerät kommt so für denselben Verlauf auf dieselben Abstände.

### Unvollständiger Verlauf

Haben beide Fassungen eigene Abfragen, reicht aber ein Verlauf nicht bis zur ersten
Abfrage zurück, lässt er sich nicht von vorn abspielen, etwa bei einer Karte, die mit Lernstand,
aber ohne Verlauf in den Stapel kam. Dann
setzt das Zusammenführen die Fassung fort, deren letzte Abfrage früher war: Es wendet die
Abfragen, die nur die andere hat, der Reihe nach auf ihren Lernstand an. Eine Abfrage, die
vor der letzten Abfrage dieser Fassung liegt, kommt nur in den Verlauf und erhöht die Zahl
der Abfragen, ändert den Lernstand aber nicht.

## Ausgesetzte Karten

Ob eine Karte [ausgesetzt](Stapel-und-Karten#karten-aussetzen) ist, gehört nicht zum
Inhalt: Auch das iPhone setzt Karten aus, und das soll nicht die Änderungen am Inhalt
verdrängen, die der Mac inzwischen gemacht hat. Stattdessen merkt sich jede Karte, wann
sie zuletzt ausgesetzt oder wieder aufgenommen wurde, auf die Sekunde genau.

Für eine Karte, die in beiden Fassungen steht, gilt die Fassung, die das zuletzt geändert
hat. Bei Gleichstand, oder wenn keine der beiden es je geändert hat, gilt die Fassung mit
dem Inhalt. Eine Karte, die nur eine Fassung hat, kommt oder fällt mit dem Inhalt, wie sie
ist.

Ältere App-Versionen (bis 0.8.0) kennen das Aussetzen nicht: Sie fragen ausgesetzte Karten
ab und verlieren das Kennzeichen beim Sichern.

## Fortschritt

Die [Tagesstände](Statistik-und-Reifegrad#tagesstände) beider Fassungen werden nach Tagen
vereinigt. Für einen Tag, den beide haben, gilt der Tagesstand der Fassung mit mehr Tagen,
bei gleich vielen der aus der Fassung mit dem Inhalt. Danach schreibt die App den
Tagesstand des heutigen Tags neu, mit den zusammengeführten Karten.

## Rückgängig

Wie jede Änderung am Stapel liefert das Zusammenführen die Änderung mit, die es
zurücknimmt: Karten, Verläufe, Lernoptionen, Fortschritt und der Zeitstempel des Inhalts
kehren zum Stand davor zurück. Nur den Tagesstand des aktuellen Tags schreibt die App
dabei neu, wie bei jedem Rückgängigmachen.

## In beide Richtungen gleich

Führt der Mac die Fassung des iPhones zusammen und das iPhone die des Macs, kommen beide
auf denselben Stapel. Ausnahmen:

- Die Zeitpunkte von Abfragen, die beide Fassungen haben, können sich in
  Sekundenbruchteilen unterscheiden: Die Datei speichert nur ganze Sekunden, der Stapel im
  Speicher genauer.
- Haben beide Fassungen denselben Zeitstempel des Inhalts, aber verschiedenen Inhalt,
  gewinnt jeweils der eigene. Das kommt nur bei Fassungen vor, die zuletzt eine
  App-Version ohne diesen Zeitstempel geändert hat.
