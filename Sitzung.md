Eine Sitzung fragt eine feste Auswahl von Karten am Stück ab, bis alle erledigt sind oder
der Lernende aufhört. Es gibt zwei Arten:

- **Lernsitzung**: über die fälligen Karten. Ihre Abfragen ändern den Lernstand und
  stehen im Verlauf.
- **Üben**: über die Fehler einer vorigen Sitzung. Es ändert keinen Lernstand und
  schreibt nichts in den Verlauf.

Code: [`StudySession`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Packages/VocabCore/Sources/VocabCore/Session/StudySession.swift), [`Practice`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Packages/VocabCore/Sources/VocabCore/Session/Practice.swift), [`Session`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Packages/VocabCore/Sources/VocabCore/Session/Session.swift), [`SessionQueue`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Packages/VocabCore/Sources/VocabCore/Session/SessionQueue.swift) und [`SessionMode`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Packages/VocabCore/Sources/VocabCore/Session/SessionMode.swift) in
[`Packages/VocabCore/Sources/VocabCore/Session/`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/tree/main/Packages/VocabCore/Sources/VocabCore/Session).

## Welche Karten eine Lernsitzung abfragt

Fällig ist jede neue Karte, jede Karte, die lernt oder erneut lernt, und jede Karte, deren
Abstand abgelaufen ist, außer den
[ausgesetzten Karten](Stapel-und-Karten#karten-aussetzen). Davon nimmt die Sitzung
höchstens so viele, wie die Lernoptionen erlauben (Standard 100 Karten, neue Karten
unbegrenzt), in dieser Rangfolge:

1. Karten, die lernen oder erneut lernen.
2. Karten in der Wiederholungsphase, die mit der niedrigsten Abrufwahrscheinlichkeit
   zuerst. Die Wahrscheinlichkeit wird auf 2 % abgerundet, damit Karten ähnlicher
   Dringlichkeit gemischt kommen.
3. Neue Karten.

Neue Karten füllen also nur den Rest einer Sitzung. So können sie fällige Wiederholungen
nicht verdrängen, deren Abrufwahrscheinlichkeit jeden Tag weiter sinkt. Innerhalb
derselben Stufe entscheidet der Zufall.

Wird eine Karte während der Sitzung ausgesetzt, in der Sitzung selbst oder auf dem
anderen Gerät, verlässt sie die Sitzung; ebenso eine gelöschte Karte.

## In welcher Reihenfolge

Die ausgewählten Karten durchlaufen drei Stufen, dieselbe Idee wie in MacVocTrain 1:

```
Rückstand ──(Blöcke zu 25, gemischt)──▶ Bereitstellung ──▶ Rotation (10 Karten)
```

- Der **Rückstand** hält alle übrigen Karten, die dringendste vorn.
- Die **Bereitstellung** holt die nächsten 25 Karten aus dem Rückstand und mischt sie.
- Die **Rotation** hält bis zu 10 Karten, die reihum drankommen. Wird ein Platz frei,
  rückt die nächste Karte aus der Bereitstellung nach.

Die nächste Karte wählt der Zufall aus der vorderen Hälfte der Rotation; danach kommt sie
ans Ende. Daraus folgt:

- Dieselbe Karte kommt nie zweimal hintereinander, solange andere übrig sind.
- Eine Karte mit „Nochmal“ kommt nach einigen anderen Karten wieder, bei voller Rotation
  nach frühestens fünf.
- Eine Karte verlässt die Rotation, sobald sie in der Wiederholungsphase ist. Eine neue
  Karte braucht dafür so viele „Gut“, wie die Lernoptionen Lernschritte vorsehen (siehe
  [Planung](Planung#lernschritte)).

## Aufhören

- **Abschließen** nimmt keine neuen Karten mehr in die Rotation. Die Sitzung fragt nur
  noch die Karten ab, die schon einmal drankamen, bis sie in der Wiederholungsphase sind.
  So bleibt keine Karte halb gelernt zurück.
- **Beenden** hört sofort auf. Lernende Karten bleiben fällig und kommen in der nächsten
  Sitzung zuerst.
- **⌘Z** nimmt auf dem Mac die letzte Abfrage zurück, samt Position in der Sitzung.
  Bewertet der Lernende gleich, ergibt sich derselbe Abstand (siehe
  [Streuung](Planung#streuung)).

## Fehler und Üben

Ein Fehler ist eine Karte, die in der Sitzung mindestens einmal „Nochmal“ bekam. Nach
der Sitzung lassen sich die Fehler üben: Die Karten kommen gemischt, mit derselben
Rotation wie oben. Eine Karte, die beim Üben wieder „Nochmal“ bekommt, braucht so viele
„Gut“ wie in der Lernsitzung; die übrigen Karten sind nach einem gewussten Durchgang
fertig. Ausgesetzte Fehler übt man nicht mit.

Üben ändert den Lernstand nicht. FSRS hätte von einer zweiten Abfrage am selben Tag
ohnehin kaum etwas, und der Plan bleibt so unabhängig davon, wie oft jemand übt.

## Mac und iPhone

Der Mac fragt mit getippter Eingabe ab (siehe [Eingabeprüfung](Eingabeprüfung)),
das iPhone mit aufgedeckter Antwort. Auswahl, Reihenfolge und Lernschritte sind gleich.
Jede Abfrage hält ihre Art im Verlauf fest (siehe
[Planung](Planung#aufgedeckte-abfragen)).
