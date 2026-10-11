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

- **`MacVocTrainNg/`**: die Mac-App (SwiftUI, macOS 14+). Legt Stapel an, bearbeitet
  Karten, lernt mit getippter Eingabe, importiert und exportiert.
- **`VocTrain/`**: die iPhone-App (iOS 17+). Sie lernt nur, mit aufgedeckter Antwort,
  und bearbeitet keine Karten.
- **`Shared/`**: in beide Apps kompiliert. Das Dokument und was es braucht, das
  Zusammenführen über iCloud Drive und der eine String Catalog. Code kommt nur hierher,
  wenn die iPhone-App ihn nutzt und er kein AppKit braucht.
- **`Packages/VocabCore`**: alles Fachliche, ohne UI-Imports. Die Typen sind Werttypen
  und `Sendable`; das Paket ist ohne Xcode-Projekt testbar.

Die App-Schicht ist bewusst dünn. Fachliche Logik gehört nach `VocabCore`, auch wenn nur
eine App sie braucht.

## Module von VocabCore

Unter
[`Packages/VocabCore/Sources/VocabCore/`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/tree/main/Packages/VocabCore/Sources/VocabCore):

- **Model**: `Card`, `Deck`, `DeckChange`, das Dateiformat (`DeckFile`,
  `ReviewLogEncoder`) und das Zusammenführen zweier Fassungen (`DeckMerge`).
- **Scheduling**: [FSRS-6](FSRS-6) und der `Scheduler` mit Lernschritten, Fälligkeit und
  Lerntagen (siehe [Planung](Planung)).
- **Session**: Lernsitzung und Üben über einer gemeinsamen `Session` (siehe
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

- **`Deck.apply(_:at:calendar:)`**: Karten und Lernoptionen ändern sich nur hier. Die
  Methode wendet eine `DeckChange` an und gibt die Änderung zurück, die sie umkehrt. Sie
  hält dabei den Fortschritt und `contentModified` im Takt.
- **Nur VocabCore baut `DeckChange`**: über Fabrikmethoden wie `adding`, `removing`
  oder `editingText` und über `SessionMode.grade`. Lernstand und Verlauf einer Karte
  kann die App deshalb nicht selbst setzen. Tests erreichen den vollen
  `Card.init` über `@testable`.

## Das Dokument

[`VocabularyDocument`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Shared/Document/VocabularyDocument.swift)
ist ein `ReferenceFileDocument` auf dem Main Actor, in beiden Apps dasselbe.

- **Jede Änderung über seine Methoden**: Sie registrieren die umkehrende Änderung als
  Undo-Aktion. Daran erkennt SwiftUI auch, dass das Dokument ungesicherte Änderungen hat.
  `deck` wird nirgends sonst geändert.
- **Eigener Undo-Manager**: `DocumentView` (auf dem iPhone `DeckView`) setzt ihn aus
  der Umgebung, Tests setzen ihn selbst. Aufrufer reichen keinen durch.
- **Zwei Kanäle für Beobachter**: Views beobachten das Dokument mit `@ObservedObject`
  und hören vor jeder Änderung davon. Alle anderen, etwa `DueCardCounter` und
  `SessionViewModel`, hören auf `deckDidChange`, das nach der Änderung sendet. Warum
  das Dokument dafür `ObservableObject` bleibt, steht in
  [ADR 0003](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/docs/adr/0003-dokument-bleibt-observableobject.md).
- **Sichern im Hintergrund**: `snapshot` liest nicht `deck`, sondern eine Kopie hinter
  einem Lock, weil NSDocument es auf einem anderen Thread aufrufen kann.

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
  `DeckFile.currentVersion` nur aus, wenn dieser Verlust hinnehmbar ist. Sonst, und bei
  inkompatiblen Änderungen, steigt sie, und ältere Apps lehnen den Stapel ab. Die
  Versionen 1 und 2 stammen von vor der ersten Veröffentlichung und werden nicht mehr
  gelesen.
- **Verlauf inkrementell**: `ReviewLogEncoder` kodiert beim Sichern nur, was sich
  geändert hat. Das setzt voraus, dass der Verlauf einer Karte nur am Ende wächst oder
  als Ganzes ersetzt wird.

## Neu lesen und Zusammenführen

NSDocument auf dem Mac und UIDocument auf dem iPhone lesen einen Stapel von selbst neu,
wenn das andere Gerät die Datei ändert. Das Fenster oder die Szene bekommt dann ein neues
Dokument.

- **`VersionMerger`** (in `Shared/`) lebt so lange wie das Fenster oder die Szene. Er
  führt zusammen, was der Datei fehlt und was iCloud Drive als Fassungen im Konflikt
  aufhebt, über `VocabularyDocument.merge(_:)`. Wie, steht unter
  [Zusammenführen](Zusammenführen) und
  [Mac und iPhone über iCloud Drive](Mac-und-iPhone-über-iCloud-Drive).
- **File Presenter fragen das Dokument nicht synchron**: Schreibt gerade ein anderer
  Prozess, würden beide aufeinander warten. Die Rückrufe reichen Ereignisse nur an den
  Main Actor weiter.
- **Hintergrund**: Die iPhone-App lässt die Datei los, solange sie im Hintergrund ist.

## Xcode-Projekt

Das Projekt nutzt synchronisierte Ordner: Neue Dateien in `MacVocTrainNg/`,
`MacVocTrainNgTests/`, `VocTrain/` und `VocTrainTests/` gehören ohne Änderung der
Projektdatei zum Target. Signiert wird ad hoc oder mit dem Team aus der nicht
eingecheckten `Config/Signing.local.xcconfig`, siehe README.

## Tests und CI

- **Kern**: `swift test` in `Packages/VocabCore`, schnell und ohne Xcode-Projekt.
- **Apps**: `xcodebuild … test` mit den Schemas `MacVocTrainNg` und `VocTrain`, das
  zweite im iPhone-Simulator.
- **Lint**: `swift-format lint --strict` über alle Quellordner, Einstellungen in
  `.swift-format`.
- **Übersetzungen**: `Tools/check-localizations.swift` prüft nach den Builds, dass jeder
  Text beider Apps im String Catalog steht und eine deutsche Übersetzung hat.
- **CI**: [`.github/workflows/ci.yml`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/.github/workflows/ci.yml)
  läuft bei jedem Pull Request und nach jedem Push auf `main`. Ihr einziger Job `test`
  prüft swift-format, baut und testet beide Apps mit Warnungen als Fehlern, prüft die
  Übersetzungen und baut die Release-Konfiguration für Apple Silicon und Intel. Was er
  prüft, steht im Kopfkommentar der Datei.
