MacVocTrain besteht aus zwei Apps, einem gemeinsamen Ordner und einem Swift Package mit
der ganzen Fachlogik. Diese Seite zeigt, wie die Teile zusammenhängen und welche Regeln
für Änderungen gelten. Die Kurzfassung für Agenten steht in
[`CLAUDE.md`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/CLAUDE.md),
Bauen und Testen im
[README](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/README.md).

## Schichten

```
  MacVocTrainNg (Mac-App)            VocTrain (iPhone-App)
            │                                 │
            └──────────────┬──────────────────┘
                           ▼
       Shared/: VocabularyDocument, VersionMerger, String Catalog
                           │
                           ▼
       Packages/VocabCore: Fachlogik, ohne UI, Werttypen, Sendable
```

- **[`MacVocTrainNg/`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/tree/main/MacVocTrainNg)**: die Mac-App (SwiftUI, macOS 14+). Legt Stapel an, bearbeitet
  Karten, lernt mit getippter Eingabe, importiert und exportiert.
- **[`VocTrain/`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/tree/main/VocTrain)**: die iPhone-App (iOS 17+). Sie lernt nur, mit aufgedeckter Antwort,
  und bearbeitet keine Karten. Stapel öffnet und sichert sie selbst, ohne
  `DocumentGroup` (siehe [Das Dokument](#das-dokument)).
- **[`Shared/`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/tree/main/Shared)**: in beide Apps kompiliert. Das Dokument und was es braucht, das
  Zusammenführen über iCloud Drive und der eine String Catalog. Code kommt nur hierher,
  wenn die iPhone-App ihn nutzt und er kein AppKit braucht.
- **[`Packages/VocabCore`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/tree/main/Packages/VocabCore)**: alles Fachliche, ohne UI-Imports. Die Typen sind Werttypen
  und `Sendable`; das Paket ist ohne Xcode-Projekt testbar.

Die App-Schicht ist bewusst dünn. Fachliche Logik gehört nach `VocabCore`, auch wenn nur
eine App sie braucht.

## Module von VocabCore

Unter
[`Packages/VocabCore/Sources/VocabCore/`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/tree/main/Packages/VocabCore/Sources/VocabCore):

- **Model**: [`Card`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Packages/VocabCore/Sources/VocabCore/Model/Card.swift), [`Deck`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Packages/VocabCore/Sources/VocabCore/Model/Deck.swift), [`DeckChange`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Packages/VocabCore/Sources/VocabCore/Model/DeckChange.swift), das Dateiformat ([`DeckFile`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Packages/VocabCore/Sources/VocabCore/Model/DeckFile.swift),
  [`ReviewLogEncoder`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Packages/VocabCore/Sources/VocabCore/Model/ReviewLogEncoder.swift)) und das Zusammenführen zweier Fassungen ([`DeckMerge`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Packages/VocabCore/Sources/VocabCore/Model/DeckMerge.swift)).
- **Scheduling**: [FSRS-6](FSRS-6) und der [`Scheduler`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Packages/VocabCore/Sources/VocabCore/Scheduling/Scheduler.swift) mit Lernschritten, Fälligkeit und
  Lerntagen (siehe [Planung](Planung)).
- **Session**: Lernsitzung und Üben über einer gemeinsamen [`Session`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Packages/VocabCore/Sources/VocabCore/Session/Session.swift) (siehe
  [Sitzung](Sitzung)).
- **Check**: die Prüfung der Eingabe und der Zeichen-Diff (siehe
  [Eingabeprüfung](Eingabeprüfung)).
- **Optimization**: eigene FSRS-Parameter aus dem Verlauf, ein Port von fsrs-rs (siehe
  [Parameter-Optimierung](Parameter-Optimierung)).
- **Statistics**: Reifegrad-Histogramme, Fortschritt und Prognose (siehe
  [Statistik und Reifegrad](Statistik-und-Reifegrad)).
- **Search**: die Suche nach Karten, ohne Rücksicht auf Akzente.
- **Exchange**: CSV und TSV lesen und schreiben, Karten aus Tabellenzeilen.
- **Import**: der Import von Dateien aus MacVocTrain 1, der Vorgänger-App.
- **Support**: Kalenderdatum ohne Zeitzone, Zufallsgenerator mit Startwert.

## Änderungen am Stapel

- **[`Deck.apply(_:at:calendar:)`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Packages/VocabCore/Sources/VocabCore/Model/DeckChange.swift)**: Karten und Lernoptionen ändern sich nur hier. Die
  Methode wendet eine `DeckChange` an und gibt die Änderung zurück, die sie umkehrt. Sie
  hält dabei den Fortschritt und `contentModified` im Takt.
- **Nur VocabCore baut `DeckChange`**: über Fabrikmethoden wie `adding`, `removing`
  oder `editingText` und über [`SessionMode.grade`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Packages/VocabCore/Sources/VocabCore/Session/SessionMode.swift). Lernstand und Verlauf einer Karte
  kann die App deshalb nicht selbst setzen. Tests erreichen den vollen
  [`Card.init`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Packages/VocabCore/Sources/VocabCore/Model/Card.swift) über `@testable`.

## Das Dokument

[`VocabularyDocument`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Shared/Document/VocabularyDocument.swift)
ist eine Klasse auf dem Main Actor, in beiden Apps dieselbe. Nur die Mac-App macht sie zum
`ReferenceFileDocument`, das die `DocumentGroup` von SwiftUI öffnet und sichert; diese
Erweiterung und die Methoden, die Karten und Lernoptionen bearbeiten, liegen in
[`MacVocTrainNg/Document/`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/tree/main/MacVocTrainNg/Document). Die iPhone-App nutzt keine
`DocumentGroup`: Mit ihr ließe sich der zuletzt offene Stapel beim Start nicht öffnen, ohne
dass erst die Dateiauswahl erscheint. Dort liest und sichert ein eigenes UIDocument,
[`DeckFileDocument`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/VocTrain/Document/DeckFileDocument.swift),
die Datei, und [`OpenDeck`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/VocTrain/Document/OpenDeck.swift)
behält das Dokument, solange der Stapel offen ist (siehe
[Neu lesen und Zusammenführen](#neu-lesen-und-zusammenführen)).

- **Jede Änderung über seine Methoden**: Sie registrieren die umkehrende Änderung als
  Undo-Aktion. Daran erkennt SwiftUI auch, dass das Dokument ungesicherte Änderungen hat.
  `deck` wird nirgends sonst geändert.
- **Eigener Undo-Manager**: [`DocumentView`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/MacVocTrainNg/Views/DocumentView.swift) setzt ihn über `documentSync` aus
  der Umgebung; auf dem iPhone reicht [`DeckView`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/VocTrain/Views/DeckView.swift) dort den des UIDocument herein,
  das so jede Änderung zählt und selbst sichert. Tests setzen ihn selbst. Aufrufer der
  Methoden reichen keinen durch.
- **Zwei Kanäle für Beobachter**: Views beobachten das Dokument mit `@ObservedObject`
  und hören vor jeder Änderung davon. Alle anderen, etwa [`DueCardCounter`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Shared/Document/DueCardCounter.swift) und
  [`SessionViewModel`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/MacVocTrainNg/ViewModels/SessionViewModel.swift), hören auf `deckDidChange`, das nach der Änderung sendet. Warum
  das Dokument dafür `ObservableObject` bleibt, steht in
  [ADR 0003](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/docs/adr/0003-dokument-bleibt-observableobject.md).
- **Sichern im Hintergrund**: `snapshot` liest nicht `deck`, sondern `deckToSave`, eine
  Kopie hinter einem Lock, weil NSDocument es auf einem anderen Thread aufrufen kann. Das UIDocument
  der iPhone-App holt die Datei über `fileWrapper()` aus derselben Kopie.

## Abfragen zurücknehmen

Auch eine Abfrage lässt sich zurücknehmen, samt Position in der Sitzung.
`SessionMode.grade` gibt die Änderung am Stapel zurück; die App reicht sie mit einem
[`UndoCompanion`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Shared/Support/UndoCompanion.swift)
an `applyReview(_:alongside:)`. Der Begleiter stellt die `Session` wieder her. Das
Dokument führt ihn in derselben Undo-Aktion aus, direkt nach der Karte. Von Sitzungen
weiß das Dokument sonst nichts.

## Dateiformat

Ein Stapel ist ein Paket mit `deck.json` (Lernoptionen, Karten mit Lernstand,
Fortschritt) und `reviews.jsonl` (Verlauf, eine Zeile je Abfrage), siehe
[`DeckFile`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Packages/VocabCore/Sources/VocabCore/Model/DeckFile.swift).

- **Schlüssel**: Sie heißen wie die Begriffe im Glossar. Nur die privaten Records in
  `DeckFile` kennen sie; die Fachtypen sind nicht `Codable`.
- **Fehlende Schlüssel**: Sie bekommen Standardwerte. So liest eine neuere App ältere
  Stapel, und eine ältere App liest neuere Stapel derselben Version, verwirft beim
  Sichern aber unbekannte Schlüssel und Dateien.
- **Version erhöhen**: Ein neues Feld oder eine neue Datei kommt ohne höhere
  [`DeckFile.currentVersion`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Packages/VocabCore/Sources/VocabCore/Model/DeckFile.swift) nur aus, wenn dieser Verlust hinnehmbar ist. Sonst, und bei
  inkompatiblen Änderungen, steigt sie, und ältere Apps lehnen den Stapel ab. Die
  Versionen 1 und 2 stammen von vor der ersten Veröffentlichung und werden nicht mehr
  gelesen.
- **Verlauf inkrementell**: `ReviewLogEncoder` kodiert beim Sichern nur, was sich
  geändert hat. Das setzt voraus, dass der Verlauf einer Karte nur am Ende wächst oder
  als Ganzes ersetzt wird.

## Neu lesen und Zusammenführen

NSDocument auf dem Mac und das UIDocument der iPhone-App lesen einen Stapel von selbst
neu, wenn das andere Gerät die Datei ändert. Auf dem Mac bekommt das Fenster dann ein
neues Dokument, und eine Lernsitzung endet. Auf dem iPhone behält der offene Stapel sein
Dokument: `OpenDeck` reicht das gelesene Deck an den `VersionMerger` weiter, der es
hineinführt, sobald die Datei wieder bearbeitbar ist. Danach leert `OpenDeck` den
Undo-Stapel, damit „Widerrufen“ nicht hinter den Abgleich zurückgreift. Eine Lernsitzung
läuft weiter.

- **[`VersionMerger`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Shared/Document/VersionMerger.swift)** (in [`Shared/`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/tree/main/Shared)) lebt so lange wie das Fenster oder der offene Stapel. Er
  führt zusammen, was die App beim Neulesen bekommt, und was iCloud Drive als Fassungen
  im Konflikt aufhebt, in beiden Apps an dieser einen Stelle, über [`VocabularyDocument.merge(_:)`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Shared/Document/VocabularyDocument.swift). Wie, steht unter
  [Zusammenführen](Zusammenführen) und
  [Mac und iPhone über iCloud Drive](Mac-und-iPhone-über-iCloud-Drive). Zwei Aufgaben
  gibt er ab: [`SaveScheduler`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Shared/Document/SaveScheduler.swift) sichert ein paar
  Sekunden nach jeder Änderung, [`FileWatch`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Shared/Document/FileWatch.swift)
  beobachtet die Datei und meldet, wenn sie sich ändert. Wie gesichert wird, gibt jede App
  vor: der Mac über das NSDocument, das iPhone über sein `DeckFileDocument`.
- **File Presenter fragen das Dokument nicht synchron**: Schreibt gerade ein anderer
  Prozess, würden beide aufeinander warten. Die Rückrufe reichen Ereignisse nur an den
  Main Actor weiter.
- **Hintergrund**: Die iPhone-App lässt die Datei los, solange sie im Hintergrund ist.

## Xcode-Projekt

Das Projekt nutzt synchronisierte Ordner: Neue Dateien in [`MacVocTrainNg/`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/tree/main/MacVocTrainNg),
[`MacVocTrainNgTests/`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/tree/main/MacVocTrainNgTests), [`VocTrain/`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/tree/main/VocTrain) und [`VocTrainTests/`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/tree/main/VocTrainTests) gehören ohne Änderung der
Projektdatei zum Target. Signiert wird ad hoc oder mit dem Team aus der nicht
eingecheckten `Config/Signing.local.xcconfig`, siehe README.

## Tests und CI

- **Kern**: `swift test` in [`Packages/VocabCore`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/tree/main/Packages/VocabCore), schnell und ohne Xcode-Projekt.
- **Apps**: `xcodebuild … test` mit den Schemas `MacVocTrainNg` und `VocTrain`, das
  zweite im iPhone-Simulator.
- **Lint**: `swift-format lint --strict` über alle Quellordner, Einstellungen in
  [`.swift-format`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/.swift-format).
- **Übersetzungen**: [`Tools/check-localizations.swift`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Tools/check-localizations.swift) prüft nach den Builds, dass jeder
  Text beider Apps im String Catalog steht und eine deutsche Übersetzung hat.
- **CI**: [`.github/workflows/ci.yml`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/.github/workflows/ci.yml)
  läuft bei jedem Pull Request und nach jedem Push auf `main`. Ihr einziger Job `test`
  prüft swift-format, baut und testet beide Apps mit Warnungen als Fehlern, prüft die
  Übersetzungen und baut die Release-Konfiguration für Apple Silicon und Intel. Was er
  prüft, steht im Kopfkommentar der Datei.
