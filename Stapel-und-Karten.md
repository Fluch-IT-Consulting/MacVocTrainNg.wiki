Ein Stapel ist eine Datei mit Karten, ihren Lernoptionen und ihrem Fortschritt. Angelegt
und bearbeitet wird er nur in der Mac-App; die iPhone-App lernt mit ihm und kann Karten
aussetzen, ändert sie aber sonst nicht. Jede Änderung am Stapel lässt sich mit ⌘Z
widerrufen.

Code: [`VocabularyDocument`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Shared/Document/VocabularyDocument.swift) in [`Shared/Document/`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/tree/main/Shared/Document), die Ansichten in
[`MacVocTrainNg/Views/`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/tree/main/MacVocTrainNg/Views), [`CardText`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Packages/VocabCore/Sources/VocabCore/Model/CardText.swift), [`Deck`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Packages/VocabCore/Sources/VocabCore/Model/Deck.swift) und [`DeckChange`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Packages/VocabCore/Sources/VocabCore/Model/DeckChange.swift) in
[`Packages/VocabCore/Sources/VocabCore/Model/`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/tree/main/Packages/VocabCore/Sources/VocabCore/Model).

## Stapel anlegen

Ablage > Neu legt einen leeren Stapel an. Sein Name ist der Dateiname, den er beim
ersten Sichern bekommt. Die Datei hat die Endung `.voctrain`; legt man sie in iCloud
Drive, kann auch das iPhone mit ihr lernen (siehe
[Lernen auf dem iPhone](Lernen-auf-dem-iPhone)).

## Die Kartenliste

Das Fenster zeigt entweder die Karten oder die Statistik. Umschalten lässt sich in der
Symbolleiste oder im Menü Lernen mit ⌘1 (Karten) und ⌘2 (Statistik).

Die Kartenliste ist eine Tabelle mit den Spalten Frage, Antwort, Hinweis, Reifegrad und
Fällig. Ein Klick auf einen Spaltenkopf sortiert nach dieser Spalte; neue Karten stehen
beim Sortieren nach „Fällig“ vorn, ausgesetzte hinten. Die Statusleiste darunter zählt die
Karten, wie viele davon fällig sind und, falls es welche gibt, wie viele ausgesetzt sind.

<p align="center"><img src="images/mac-kartenliste.png" alt="Kartenliste eines Stapels auf dem Mac"></p>

Das Suchfeld „Karten durchsuchen“ findet Karten nach Frage, Antwort und Hinweis. Groß-
und Kleinschreibung und Akzente zählen dabei nicht: `dzien` findet `dzień`.

Code: [`CardListView`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/MacVocTrainNg/Views/CardListView.swift), [`CardTable`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/MacVocTrainNg/ViewModels/CardTable.swift), [`CardSearchIndex`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Packages/VocabCore/Sources/VocabCore/Search/CardSearchIndex.swift).

## Karten anlegen

Über der Liste stehen drei Felder: Frage, Antwort und Hinweis (optional). Frage und
Antwort müssen ausgefüllt sein; Leerraum am Anfang und Ende fällt weg.

- **↩** springt ins nächste leere Pflichtfeld oder legt die Karte an, sobald Frage und
  Antwort da sind. Danach sind die Felder leer und der Cursor steht wieder in der Frage.
- **Alternativen** stehen in der Antwort, durch `/` getrennt, etwa `Haus / Gebäude`. Wie
  die App sie beim Lernen prüft, steht unter
  [Eingabeprüfung](Eingabeprüfung#alternativen).
- **Der Hinweis** erscheint beim Lernen unter der Frage, etwa für eine Wortart oder
  einen Zusammenhang.
- **Doppelte Fragen**: Gibt es schon eine Karte mit derselben Frage, zeigt die App
  „Bereits im Stapel“ mit dieser Karte. Groß- und Kleinschreibung zählen dabei nicht.
  Anlegen lässt sich die Karte trotzdem.

Code: [`AddCardForm`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/MacVocTrainNg/Views/AddCardForm.swift).

## Karten ansehen und bearbeiten

- **Details**: Der Knopf „Details“ in der Symbolleiste blendet rechts die Details der
  ausgewählten Karte ein: Frage, Antwort und Hinweis, den Lernstand (Reifegrad, Phase,
  Fällig, Stabilität, Schwierigkeit, Abrufwahrscheinlichkeit, Abfragen, Vergessen,
  Letzte Abfrage) und die letzten 50 Einträge des Verlaufs. Bei mehreren ausgewählten
  Karten bietet die Spalte nur „Aussetzen“ oder „Wieder aufnehmen“, „Lernstand
  zurücksetzen“ und „Löschen“.
- **Bearbeiten**: „Bearbeiten …“ im Kontextmenü, in den Details oder ein Doppelklick auf
  eine Karte öffnet „Karte bearbeiten“. Der Stapel ändert sich erst mit „Sichern“;
  „Abbrechen“ verwirft die Änderung. ⌘Z im Fenster nimmt dort nur das Tippen zurück.
  Der Lernstand der Karte bleibt beim Bearbeiten erhalten. Auch während einer
  Lernsitzung lässt sich die abgefragte Karte bearbeiten (siehe
  [Lernen auf dem Mac](Lernen-auf-dem-Mac#eine-karte-korrigieren)).
- **Löschen**: „Löschen“ im Kontextmenü, in den Details oder die Rückschritttaste
  löscht die ausgewählten Karten, ohne Rückfrage. ⌘Z holt sie zurück.

Ein Doppelklick auf mehrere ausgewählte Karten zeigt ihre Details statt des
Bearbeitens.

<p align="center"><img src="images/mac-karte-bearbeiten.png" alt="Blatt „Karte bearbeiten“ mit dem Hinweis „Bereits im Stapel“"></p>

Code: [`CardInspector`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/MacVocTrainNg/Views/CardInspector.swift), [`CardEditSheet`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/MacVocTrainNg/Views/CardEditSheet.swift).

## Karten aussetzen

Eine Karte, die man vorerst nicht lernen will, lässt sich aussetzen, statt sie zu löschen.
Eine ausgesetzte Karte ist nie fällig: Keine Lernsitzung fragt sie ab, auf dem Mac nicht
und auf dem iPhone nicht, und sie zählt weder bei „Jetzt fällig“ noch in den kommenden
Abfragen. Ihr Lernstand und ihr Verlauf bleiben, wie sie waren. Nimmt man sie wieder auf,
gilt ihr Lernstand wie vorher; ist ihr Abstand derweil abgelaufen, ist sie gleich fällig.

- **Aussetzen**: „Aussetzen“ im Kontextmenü oder in den Details, für eine oder mehrere
  ausgewählte Karten. Während einer Lernsitzung setzt „Karte aussetzen“ die abgefragte
  Karte aus, auf dem Mac (siehe
  [Lernen auf dem Mac](Lernen-auf-dem-Mac#eine-karte-aussetzen)) wie auf dem iPhone
  (siehe [Lernen auf dem iPhone](Lernen-auf-dem-iPhone#eine-karte-aussetzen)).
- **Wieder aufnehmen**: „Wieder aufnehmen“ an denselben Stellen, nur auf dem Mac. Sind
  unter den ausgewählten Karten ausgesetzte und andere, stehen beide Befehle da.
- **Anzeige**: In der Spalte „Fällig“ steht „Ausgesetzt“, die Details sagen „Ausgesetzt:
  Keine Lernsitzung fragt diese Karte ab.“, und die Statusleiste zählt die ausgesetzten
  Karten.

⌘Z nimmt das Aussetzen und das Wiederaufnehmen zurück. Den Inhalt des Stapels ändert
beides nicht; wie es beim Zusammenführen zählt, steht unter
[Zusammenführen](Zusammenführen#ausgesetzte-karten).

Code: [`SuspensionButtons`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/MacVocTrainNg/Views/CardListView.swift) in [`CardListView`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/MacVocTrainNg/Views/CardListView.swift), [`DeckChange.settingSuspended(_:of:in:at:)`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Packages/VocabCore/Sources/VocabCore/Model/DeckChange.swift).

## Lernstand zurücksetzen

„Lernstand zurücksetzen“ (Kontextmenü oder Details) macht die ausgewählten Karten wieder
zu neuen Karten: Frage, Antwort und Hinweis bleiben, Lernstand und Verlauf fallen weg.
Die Karten kommen in der nächsten Lernsitzung als neue Karten dran.

## Import aus CSV und TSV

Ablage > Karten importieren … liest Karten aus einer Textdatei mit einer Karte je Zeile:

- **Spalten**: Frage, Antwort und optional Hinweis, in dieser Reihenfolge. Weitere
  Spalten, etwa der Lernstand eines Exports, werden übergangen. Zeilen ohne Frage oder
  Antwort fallen weg; die Vorschau sagt, wie viele.
- **Trennzeichen**: Tabulator, Semikolon oder Komma. Die App erkennt es an den ersten
  Zeilen: Sie nimmt das Zeichen, unter dem die meisten Zeilen gleich viele Felder haben.
  Felder dürfen in Anführungszeichen stehen (RFC 4180).
- **Zeichensatz**: UTF-16 mit Byte-Order-Mark, sonst UTF-8, sonst Windows-1252, wie
  Excel unter Windows es schreibt.
- **Kopfzeile**: Beginnt die erste Zeile mit den Spaltentiteln eines Exports, „Frage“
  und „Antwort“, ist sie keine Karte. Die App erkennt die Titel in jeder ihrer Sprachen.

Vor dem Import zeigt eine Vorschau alle Karten der Datei. Karten, deren Frage schon im
Stapel oder weiter oben in der Datei steht, sind markiert und zunächst abgewählt.
„Karten importieren“ hängt die ausgewählten Karten an den Stapel an, als neue Karten
ohne Lernstand und als eine Änderung, die sich mit ⌘Z widerrufen lässt.

Code: [`CardImport`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/MacVocTrainNg/Support/CardImport.swift) und [`ImportPreviewView`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/MacVocTrainNg/Views/ImportPreviewView.swift) in [`MacVocTrainNg/`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/tree/main/MacVocTrainNg), [`CardImporter`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Packages/VocabCore/Sources/VocabCore/Exchange/CardImporter.swift) und
[`DelimitedText`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Packages/VocabCore/Sources/VocabCore/Exchange/DelimitedText.swift) in [`Packages/VocabCore/Sources/VocabCore/Exchange/`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/tree/main/Packages/VocabCore/Sources/VocabCore/Exchange).

## Export

Ablage > Karten exportieren … schreibt alle Karten des Stapels in eine Datei:

- **Format**: CSV (durch Kommas getrennt) oder TSV (durch Tabulatoren getrennt), in
  UTF-8 mit Byte-Order-Mark, damit Excel den Zeichensatz erkennt.
- **Spalten**: eine Kopfzeile, dann Frage, Antwort und Hinweis je Karte.
- **Mit Lernstand**: drei weitere Spalten, der Reifegrad, der Lerntag, an dem die Karte
  fällig ist (als Datum `JJJJ-MM-TT`, leer bei neuen Karten), und die Zahl der Abfragen.

Ein Export lässt sich wieder importieren; der Lernstand kommt dabei nicht mit.

Code: [`CardExport`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/MacVocTrainNg/Support/CardExport.swift).

## Lernoptionen

Die Lernoptionen gelten für einen Stapel und stehen in seiner Datei. Sie öffnen sich
über den Knopf „Lernoptionen“ in der Symbolleiste oder Lernen > Lernoptionen …; während
einer Sitzung nicht. Änderungen gelten erst mit „Sichern“, „Standardwerte“ stellt alle
Werte zurück.

<p align="center"><img src="images/mac-lernoptionen.png" alt="Blatt mit den Lernoptionen eines Stapels"></p>

| Option | Bedeutung | Standard |
|---|---|---|
| Angestrebte Abrufquote | Bei welcher Abrufwahrscheinlichkeit eine Karte in der Wiederholungsphase wieder drankommt, 70 % bis 97 % (siehe [Planung](Planung#vom-lernstand-zum-abstand)) | 90 % |
| Karten pro Sitzung | Höchstzahl der Karten einer Lernsitzung, 1 bis 9 999 oder unbegrenzt (siehe [Sitzung](Sitzung#welche-karten-eine-lernsitzung-abfragt)) | 100 |
| Neue Karten pro Sitzung | Höchstzahl der neuen Karten darin | unbegrenzt |
| Lernschritte pro Karte | Wie oft eine lernende Karte „Gut“ braucht, 1 bis 5 (siehe [Planung](Planung#lernschritte)) | 2 |
| Groß-/Kleinschreibung beachten | Ob die Eingabeprüfung Groß- und Kleinschreibung unterscheidet (siehe [Eingabeprüfung](Eingabeprüfung#was-vor-dem-vergleich-angeglichen-wird)) | an |
| Abstände streuen | Verschiebt Abstände ein wenig, damit zusammen gelernte Karten nicht immer zusammen wiederkommen (siehe [Planung](Planung#streuung)) | an |
| Längster Abstand | Obergrenze für Abstände, 30 bis 36 500 Tage | 36 500 Tage |

Wer bei einer Höchstzahl „Unbegrenzt“ abwählt, beginnt bei 100 Karten pro Sitzung und
20 neuen Karten pro Sitzung.

Unter „Algorithmus-Parameter“ berechnet die App eigene FSRS-Gewichte aus dem Verlauf des
Stapels und vergleicht sie mit den aktuellen (siehe
[Parameter-Optimierung](Parameter-Optimierung)). „Algorithmus-Parameter zurücksetzen“
kehrt zu den Standardgewichten zurück.

Code: [`DeckOptionsView`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/MacVocTrainNg/Views/DeckOptionsView.swift), [`ParametersSection`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/MacVocTrainNg/Views/ParametersSection.swift), [`LearningOptions`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Packages/VocabCore/Sources/VocabCore/Model/Deck.swift) in
[`Packages/VocabCore/Sources/VocabCore/Model/Deck.swift`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Packages/VocabCore/Sources/VocabCore/Model/Deck.swift).

## Einstellungen

Die Einstellungen (⌘,) gelten für alle Stapel:

- **Automatisch weiter, wenn die Eingabe richtig ist** (Standard an): Eine richtige
  Eingabe bekommt „Gut“, und die nächste Karte kommt sofort. Aus, bewertet man jede
  Abfrage selbst, etwa als „Leicht“ (siehe [Lernen auf dem Mac](Lernen-auf-dem-Mac)).
- **Beim Start die zuletzt geöffneten Stapel öffnen** (Standard an): ⌥⌘Q kehrt das beim
  Beenden einmal um.

Code: [`PreferencesView`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/MacVocTrainNg/Views/PreferencesView.swift), [`Preferences`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/MacVocTrainNg/App/MacVocTrainApp.swift) in [`MacVocTrainNg/App/MacVocTrainApp.swift`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/MacVocTrainNg/App/MacVocTrainApp.swift).

## Dateiformat

Ein Stapel ist ein Paket, ein Ordner, den der Finder als eine Datei zeigt. Darin liegen
`deck.json` mit Lernoptionen, Karten samt Lernstand und Fortschritt und `reviews.jsonl`
mit dem Verlauf, eine Zeile je Abfrage. Einzelheiten stehen im
[README](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/README.md#dateiformat).

Code: [`DeckFile`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Packages/VocabCore/Sources/VocabCore/Model/DeckFile.swift) und [`ReviewLogEncoder`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Packages/VocabCore/Sources/VocabCore/Model/ReviewLogEncoder.swift) in
[`Packages/VocabCore/Sources/VocabCore/Model/`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/tree/main/Packages/VocabCore/Sources/VocabCore/Model).
