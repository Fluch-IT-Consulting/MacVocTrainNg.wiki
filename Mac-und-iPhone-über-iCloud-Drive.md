Mac und iPhone lernen mit derselben Datei. Liegt ein Stapel in iCloud Drive, öffnen ihn
beide Apps, und jede bekommt die Abfragen der anderen. Gedacht ist der Wechsel: zu Hause
am Mac tippen, unterwegs auf dem iPhone aufdecken. Eine eigene Synchronisation hat
MacVocTrain nicht; iCloud Drive trägt die Datei hinüber, und die Apps führen zusammen, was
dabei auseinanderläuft.

Code: [`VersionMerger`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Shared/Document/VersionMerger.swift), [`SaveScheduler`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Shared/Document/SaveScheduler.swift), [`FileWatch`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Shared/Document/FileWatch.swift) und [`FileVersionStore`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Shared/Document/FileVersionStore.swift) in [`Shared/Document/`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/tree/main/Shared/Document), dazu
[`FileVersionStore+NSDocument.swift`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/MacVocTrainNg/Document/FileVersionStore+NSDocument.swift) in [`MacVocTrainNg/Document/`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/tree/main/MacVocTrainNg/Document) sowie
[`OpenDeck`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/VocTrain/Document/OpenDeck.swift) und [`DeckFileDocument`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/VocTrain/Document/DeckFileDocument.swift) in [`VocTrain/Document/`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/tree/main/VocTrain/Document). Wie zwei Fassungen zu einer
werden, beschreibt [Zusammenführen](Zusammenführen).

## Einrichten

1. Den Stapel auf dem Mac in iCloud Drive sichern oder dorthin bewegen, in einen
   beliebigen Ordner.
2. Auf dem iPhone VocTrain öffnen und den Stapel im Dateibrowser wählen, unter „iCloud
   Drive“ in demselben Ordner.

Die iPhone-App öffnet den Stapel an Ort und Stelle; sie legt keine Kopie an. Sie lernt
nur: Karten anlegen, bearbeiten oder löschen und die Lernoptionen ändern geht allein auf
dem Mac. Das iPhone fragt mit aufgedeckter Antwort ab, der Mac mit getippter Eingabe;
beide Arten stehen im Verlauf, und aufgedeckte Abfragen zählen gedämpft (siehe
[Planung](Planung#aufgedeckte-abfragen)).

## Was die Apps tun

- **Bald sichern**: Beide Apps sichern den Stapel fünf Sekunden nach jeder Änderung, etwa
  nach einer Abfrage. So kommen die Abfragen bald beim anderen Gerät an, und Konflikte
  werden selten. iCloud Drive braucht für eine Fassung ohnehin rund eine Minute.
- **Neu lesen**: Ändert das andere Gerät die Datei, liest die App sie neu. Das Fenster auf
  dem Mac zeigt dann den neuen Stand; auf dem iPhone kommt er in den offenen Stapel.
- **Nichts verlieren**: Hatte der alte Stand etwas, das der Datei fehlt, etwa Abfragen,
  die noch nicht gesichert waren, führt die App es in den neuen Stand zusammen.
- **Konflikte lösen**: Hat iCloud Drive zwei Fassungen behalten, weil beide Geräte
  geändert haben, führt die App sie zusammen, sichert und markiert den Konflikt erst
  danach als gelöst. Das tut sie beim Öffnen, nach dem Neulesen und immer, wenn sich die
  Datei ändert.
- **Im Hintergrund**: Geht die iPhone-App in den Hintergrund, sichert sie eine offene
  Änderung und gibt die Datei frei. Zurück im Vordergrund führt sie zusammen, was
  inzwischen kam.

## Während einer Lernsitzung

Auf dem iPhone läuft eine Lernsitzung weiter, wenn der Mac den Stapel ändert. Was der Mac
geschrieben hat, kommt in den offenen Stapel: seine Abfragen sind da, und eine Karte, die
der Mac gelöscht oder ausgesetzt hat, kommt in der Sitzung nicht mehr. „Widerrufen“ nimmt
danach nur Schritte zurück, die nach dem Abgleich kamen.

Auf dem Mac endet die Sitzung, wenn die App die Datei neu liest. Die App sagt es in einer
Meldung im Fenster unter der Überschrift „Die Lernsitzung wurde beendet“: „Der Stapel wurde
auf einem anderen Gerät geändert und neu geöffnet. Die Abfragen der Sitzung bleiben
erhalten.“ Verloren ist also nur die Sitzung, nicht ihre Abfragen. Was noch fällig ist,
fragt die nächste Lernsitzung ab; lernende Karten kommen dort zuerst (siehe
[Sitzung](Sitzung#aufhören)).

## Zusammenführen rückgängig machen

Jedes Zusammenführen ist auf dem Mac ein Schritt, den ⌘Z zurücknimmt; das Menü
„Bearbeiten“ nennt ihn „Fassungen zusammenführen“. Setzt man einen Stapel auf dem Mac auf
eine gesicherte oder ältere Version zurück, führt die App den Stand davor nicht wieder
hinein: Das Zurücksetzen bleibt.

## Worauf man achten sollte

- **Abwechselnd lernen**: Die Apps sind für den Wechsel gebaut, nicht für gleichzeitiges
  Lernen an beiden Geräten. Wer doch gleichzeitig lernt, verliert keine Abfrage, aber
  eine Sitzung auf dem Mac endet, sobald die Fassung des iPhones ankommt.
- **Karten an einem Mac bearbeiten**: Karten und Lernoptionen kommen beim Zusammenführen
  als Ganzes aus der Fassung, deren Inhalt zuletzt geändert wurde (siehe
  [Zusammenführen](Zusammenführen#inhalt)). Bearbeitet man denselben Stapel an zwei Macs,
  bevor iCloud Drive die eine Fassung zur anderen gebracht hat, gehen die Änderungen am
  Inhalt der älteren Fassung verloren; ihre Abfragen bleiben.
- **Beide Apps aktuell halten**: Eine ältere App-Version lehnt einen Stapel ab, den eine
  neuere in einem neueren Dateiformat gesichert hat. Sie meldet dann: „Dieser Stapel wurde
  mit einer neueren Version von MacVocTrain erstellt.“
- **Nicht ladbare Fassungen**: Lässt sich eine Fassung im Konflikt nicht lesen, meldet die
  App das einmal („Eine andere Fassung dieses Stapels ließ sich nicht zusammenführen“) und
  lässt den Konflikt stehen. Fassungen, die iCloud Drive noch nicht auf das Gerät geladen
  hat, führt die App später zusammen.
- **Nur Lesen**: Kann die App die Datei nicht schreiben, führt sie nichts zusammen; auf
  dem iPhone lässt sich dann nicht lernen.
