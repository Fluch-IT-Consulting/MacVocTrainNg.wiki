Auf dem Mac tippt der Lernende seine Eingabe, und die App vergleicht sie mit der Antwort
der Karte. Das Prüfergebnis schlägt eine Bewertung vor; entscheiden tut der Lernende.
Auf dem iPhone gibt es keine Eingabe, dort deckt der Lernende die Antwort auf und
bewertet sich selbst.

Code: [`ResponseChecker`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Packages/VocabCore/Sources/VocabCore/Check/ResponseChecker.swift), [`CheckResult`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Packages/VocabCore/Sources/VocabCore/Check/CheckResult.swift), [`Alignment`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Packages/VocabCore/Sources/VocabCore/Check/Alignment.swift) und [`ResponseDiff`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Packages/VocabCore/Sources/VocabCore/Check/ResponseDiff.swift) in
[`Packages/VocabCore/Sources/VocabCore/Check/`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/tree/main/Packages/VocabCore/Sources/VocabCore/Check).

## Alternativen

Eine Antwort kann aus mehreren gleichwertigen Teilen bestehen, getrennt durch `/`:

```
Haus / Gebäude
```

Die Reihenfolge ist egal. Wer `Gebäude / Haus` tippt, ist richtig; wer nur `Haus`
tippt, unvollständig. Besteht eine Antwort nur aus `/` und Leerraum, ist sie als Ganzes
eine einzige Alternative, damit die Antwort `/` die Eingabe `/` annimmt.

## Was vor dem Vergleich angeglichen wird

- **Leerraum**: führende, abschließende und mehrfache Leerzeichen zählen nicht.
- **Unicode-Zusammensetzung**: ein fertiges „ą“ und ein „a“ mit nachgestelltem Ogonek
  gelten als gleich, je nachdem, wie die Tastatur das Zeichen erzeugt.
- **Groß- und Kleinschreibung**: nur, wenn der Stapel sie nicht beachtet (Lernoptionen,
  standardmäßig beachtet).

Akzente und andere diakritische Zeichen zählen dagegen: `dzien` ist nicht `dzień`. Das
ist Absicht, denn in vielen Sprachen unterscheiden sie Wörter. Ein fehlender Akzent ist
aber ein Tippfehler und ergibt in längeren Wörtern „fast richtig“.

## Die vier Prüfergebnisse

| Prüfergebnis | Wann | Vorgeschlagene Bewertung |
|---|---|---|
| Richtig | alle Alternativen genannt, nichts Falsches | Gut |
| Unvollständig | nur ein Teil der Alternativen, nichts Falsches | Schwer |
| Fast richtig | jeder genannte Teil liegt höchstens wenige Tippfehler oder nur die Groß- und Kleinschreibung neben einer Alternative | Nochmal |
| Falsch | alles andere, auch eine leere Eingabe | Nochmal |

„Fast richtig“ schlägt „Nochmal“ vor, denn wer die Karte nur fast wusste, soll sie in der
Sitzung noch einmal sehen. Wer sich sicher ist, dass es nur ein Vertipper war, wählt
selbst „Gut“ oder „Schwer“.

## Tippfehler

Wie viele Tippfehler „fast richtig“ erlaubt, hängt von der Länge der Alternative ab:

| Länge der Alternative | erlaubte Tippfehler |
|---|---|
| unter 4 Zeichen | keiner |
| 4 bis 7 Zeichen | einer |
| ab 8 Zeichen | zwei |

Ein Tippfehler ist ein falsches, fehlendes oder überzähliges Zeichen oder zwei
vertauschte Nachbarn. Das ist der Damerau-Levenshtein-Abstand in der Variante *optimal
string alignment*. Groß- und Kleinschreibung zählt hier nie als Tippfehler, auch wenn der
Stapel sie beachtet: Ein falsch geschriebener Anfangsbuchstabe ergibt dann „fast
richtig“, nicht „falsch“.

Beispiele für die Antwort `pozdrowienie` (12 Zeichen, zwei Tippfehler erlaubt):

| Eingabe | Ergebnis |
|---|---|
| `pozdrowienie` | Richtig |
| `pozdorwienie` | Fast richtig (zwei Nachbarn vertauscht, ein Tippfehler) |
| `pozdrowenie` | Fast richtig (ein Zeichen fehlt) |
| `pozdrawianie` | Fast richtig (zwei Zeichen falsch) |
| `pozdrawiamy` | Falsch |

## Markierung

Nach der Prüfung zeigt die App die Eingabe mit markierten Abweichungen. Sie beruht auf
derselben Tabelle wie die Zählung der Tippfehler (`Alignment`), damit zwei vertauschte
Nachbarn auch als ein Fehler markiert werden und Prüfung und Anzeige nie
auseinanderlaufen.
