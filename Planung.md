[FSRS-6](FSRS-6) sagt, wie stabil eine Karte nach einer Abfrage ist. Wann sie wieder
drankommt, legt der [`Scheduler`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Packages/VocabCore/Sources/VocabCore/Scheduling/Scheduler.swift) fest: Er führt die Karte durch ihre Phasen, zählt
Lernschritte und rechnet die Stabilität in einen Abstand in Lerntagen um.

Code: [`Scheduler`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Packages/VocabCore/Sources/VocabCore/Scheduling/Scheduler.swift), [`Steps`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Packages/VocabCore/Sources/VocabCore/Scheduling/Steps.swift) und [`StudyCalendar`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Packages/VocabCore/Sources/VocabCore/Scheduling/StudyCalendar.swift) in
[`Packages/VocabCore/Sources/VocabCore/Scheduling/`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/tree/main/Packages/VocabCore/Sources/VocabCore/Scheduling). Hier weicht MacVocTrain bewusst von
py-fsrs ab, siehe [ADR 0001](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/docs/adr/0001-fsrs-statt-level-system.md#portiert-aus-py-fsrs).

## Phasen

```
              Gut × n oder Leicht                     Nochmal
  Neue Karte ───────────────────▶ Wiederholungsphase ─────────▶ Erneut lernen
      │                                  ▲                            │
      └──▶ Lernend ──────────────────────┘◀───────────────────────────┘
                     Gut × n oder Leicht         Gut × n oder Leicht
```

- **Neue Karte**: noch nie abgefragt, ohne Lernstand.
- **Lernend**: nach der ersten Abfrage, bis die Karte genug Lernschritte gesammelt hat.
- **Wiederholungsphase**: Die Karte hat einen Abstand und kommt erst nach ihm wieder.
- **Erneut lernen**: nach einem Vergessen, also „Nochmal“ in der Wiederholungsphase. Die
  Karte braucht wieder genug Lernschritte.

Lernende Karten und Karten im erneuten Lernen bleiben fällig, solange sie nicht in der
Wiederholungsphase sind. Eine Lernsitzung fragt sie deshalb so lange ab, bis sie es sind
(siehe [Sitzung](Sitzung)).

FSRS rechnet in allen Phasen mit: Auch die Abfragen beim Lernen ändern Stabilität und
Schwierigkeit, und nach einem Vergessen setzt FSRS die Stabilität herab, nicht auf null.

## Lernschritte

Ein Lernschritt ist ein „Gut“ für eine Karte, die lernt oder erneut lernt. Wie viele sie
braucht, steht in den Lernoptionen des Stapels (1 bis 5, Standard 2).

| Bewertung | Wirkung auf die Lernschritte |
|---|---|
| Nochmal | zurück auf null |
| Schwer | bleibt, wo er ist |
| Gut | einer mehr |
| Leicht | sofort genug, die Karte kommt in die Wiederholungsphase |

Anders als in Anki ist ein Lernschritt keine Wartezeit („in 10 Minuten wieder“), sondern
eine gewusste Abfrage in derselben Sitzung. Wer eine neue Karte zweimal mit „Gut“
bewertet, hat sie also zweimal hintereinander gewusst, mit einigen anderen Karten
dazwischen.

## Lerntage

Ein Lerntag beginnt um 4 Uhr morgens Ortszeit, nicht um Mitternacht. Eine Sitzung am
späten Abend und eine kurz nach Mitternacht gehören damit zum selben Tag. Abstände zählen
in Lerntagen, und eine fällige Karte steht ab 4 Uhr ihres Lerntags den ganzen Tag zur
Verfügung.

Auch FSRS zählt die vergangene Zeit in ganzen Lerntagen. Zwei Abfragen am selben
Lerntag gelten deshalb als Abfragen am selben Tag, mit der eigenen Formel für die
Stabilität (siehe [FSRS-6](FSRS-6#abfragen-am-selben-tag)).

Die Umstellung auf Sommer- und Winterzeit verschiebt den Tageswechsel nicht: Er bleibt um
4 Uhr Ortszeit. Wechselt der Rechner die Zeitzone, rechnet die nächste Abfrage mit der
neuen.

## Vom Lernstand zum Abstand

Kommt eine Karte in die Wiederholungsphase oder bleibt sie dort, bekommt sie einen
Abstand in ganzen Lerntagen:

1. FSRS rechnet aus, nach wie vielen Tagen die Abrufwahrscheinlichkeit auf die
   angestrebte Abrufquote fällt (Lernoptionen, 70 % bis 97 %, Standard 90 %).
2. Das Ergebnis wird gerundet, mindestens 1 und höchstens der größte Abstand
   (Lernoptionen, Standard 36 500 Tage).
3. Ist die Streuung eingeschaltet (Standard), verschiebt ein Zufall den Abstand ein wenig.
4. Die Karte ist ab dem Beginn des Lerntags fällig, der so viele Tage nach dem Tag der
   Abfrage liegt.

## Streuung

Karten, die am selben Tag gelernt und gleich bewertet werden, bekämen sonst für immer
dieselben Abstände und kämen immer gemeinsam dran. Die Streuung verteilt sie mit den
Bereichen von py-fsrs:

| Abstand | Spielraum |
|---|---|
| unter 2,5 Tagen | keiner |
| 2,5 bis 7 Tage | ±15 % des Anteils in diesem Bereich |
| 7 bis 20 Tage | zusätzlich ±10 % des Anteils in diesem Bereich |
| ab 20 Tagen | zusätzlich ±5 % des Anteils darüber |

Dazu kommt ein fester Tag Spielraum; der gestreute Abstand ist mindestens 2 Tage. Ein
Abstand von 30 Tagen landet so zwischen etwa 27 und 33 Tagen, einer von 365 Tagen
zwischen etwa 344 und 386.

Der Zufall hängt nur von der Karte und dem Zeitpunkt der Abfrage ab. Rechnet ein anderes
Gerät denselben Verlauf nach, etwa beim Zusammenführen von Fassungen aus iCloud Drive,
kommt es auf dieselben Fälligkeiten. Nimmt der Lernende eine Abfrage mit ⌘Z zurück und
bewertet gleich, ergibt sich derselbe Abstand.

## Aufgedeckte Abfragen

Auf dem Mac tippt der Lernende die Antwort, auf dem iPhone deckt er sie auf und bewertet
sich selbst. Jede Abfrage hält im Verlauf fest, auf welche Art sie lief. FSRS selbst
kennt nur die Bewertung. Aufdecken prägt die Antwort aber weniger ein als Tippen, und
wer die Antwort schon sieht, bewertet sich eher zu gut. Mit vollem Gewicht würden
aufgedeckte Abfragen die Abstände zu lang machen.

Deshalb gilt für eine aufgedeckte Abfrage, bei der die Karte gewusst wird (Schwer, Gut
oder Leicht): Sie behält nur ein Drittel der Stabilität, die FSRS hinzurechnet.

```
S' = S + (S_FSRS − S) / 3
```

- **„Nochmal“ zählt voll.** Wer die Antwort nicht wusste, wusste sie nicht, egal ob
  getippt oder aufgedeckt.
- **Die Schwierigkeit** rechnet FSRS unverändert.
- **Die allererste Abfrage** einer neuen Karte bekommt ihre Anfangsstabilität wie
  getippt, denn vorher gibt es keine Stabilität, an der sich ein Gewinn messen ließe.
- **Sinkt die Stabilität** ohnehin, gilt der Wert von FSRS.

Ein Beispiel mit den Standardgewichten: Eine Karte mit 11 Tagen Stabilität wird nach 11
Tagen mit „Gut“ abgefragt. Getippt steigt ihre Stabilität auf 46 Tage, aufgedeckt auf
etwa 11 + (46 − 11) / 3 ≈ 23 Tage. Sie kommt also nach rund drei statt nach gut sechs
Wochen wieder.

Die Dämpfung gilt überall, wo der Verlauf zählt: beim Bewerten, beim Nachrechnen aus dem
Verlauf (Zusammenführen, neue Parameter) und im Optimierer. Der Optimierer lernt nur aus
getippten Abfragen, weil die Selbstbewertung nach dem Aufdecken zu optimistisch ist;
aufgedeckte Abfragen zählen dort nur gedämpft in der Vorgeschichte.

Das Drittel ist gesetzt, nicht gemessen. Weil der Verlauf die Abfrageart speichert, lässt
es sich später an den eigenen Daten prüfen. Die Begründung und die erwogenen
Alternativen stehen in
[ADR 0004](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/docs/adr/0004-aufgedeckte-abfragen-gedaempft.md).

## Neue Parameter

Berechnet die App eigene [FSRS-Gewichte](FSRS-6#die-21-gewichte), rechnet sie
Stabilität und Schwierigkeit jeder Karte aus ihrem Verlauf neu. Phase und Fälligkeit
bleiben, damit sich der Plan nicht auf einen Schlag verschiebt; die neuen Werte wirken ab
der nächsten Abfrage. Karten, deren Verlauf nicht bis zur ersten Abfrage zurückreicht,
etwa aus MacVocTrain 1 importierte, behalten ihren Lernstand.
