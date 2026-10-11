MacVocTrain plant mit FSRS-6, dem *Free Spaced Repetition Scheduler* von
[open-spaced-repetition](https://github.com/open-spaced-repetition). FSRS schätzt für jede
Karte, wie gut der Lernende sie im Gedächtnis hat, und lässt sie genau dann wieder
abfragen, wenn die Chance, sie noch zu wissen, auf die angestrebte Abrufquote gefallen
ist. Warum FSRS und nicht das Level-System von MacVocTrain 1 oder SM-2, steht in
[ADR 0001](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/docs/adr/0001-fsrs-statt-level-system.md).

Diese Seite beschreibt nur das Speichermodell: wie sich der Lernstand einer Karte mit
einer Bewertung ändert. Wann eine Karte drankommt, regelt die [Planung](Planung).

Code: [`FSRS`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Packages/VocabCore/Sources/VocabCore/Scheduling/FSRS.swift) und [`FSRSParameters`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Packages/VocabCore/Sources/VocabCore/Scheduling/FSRS.swift) in
[`Packages/VocabCore/Sources/VocabCore/Scheduling/FSRS.swift`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Packages/VocabCore/Sources/VocabCore/Scheduling/FSRS.swift), portiert aus
[py-fsrs](https://github.com/open-spaced-repetition/py-fsrs) und gegen dessen
Referenzwerte getestet.

## Drei Größen

Das Modell beschreibt das Gedächtnis zu einer Karte mit drei Zahlen:

- **Stabilität** *S*: die Zahl der Tage, bis die Abrufwahrscheinlichkeit auf 90 % fällt.
  Eine Karte mit *S* = 30 weiß man nach 30 Tagen noch mit 90 % Wahrscheinlichkeit.
- **Schwierigkeit** *D*: wie schwer die Karte dem Lernenden fällt, von 1 bis 10. Sie
  bremst, wie schnell die Stabilität wächst.
- **Abrufwahrscheinlichkeit** *R*: die geschätzte Chance, die Karte jetzt zu wissen. Sie
  folgt aus *S* und der Zeit seit der letzten Abfrage.

*S* und *D* gehören zum Lernstand der Karte und werden gespeichert; *R* wird jedes Mal
ausgerechnet.

## Die Vergessenskurve

Nach *t* Tagen seit der letzten Abfrage ist

```
R(t, S) = (1 + F · t / S) ^ C,    mit C = −w20 und F = 0,9 ^ (1/C) − 1
```

*F* ist so gewählt, dass *R*(*S*, *S*) = 0,9 gilt. Mit den Standardgewichten
(*w20* = 0,1542) fällt die Kurve für eine Karte mit *S* = 10 Tagen so:

| Tage seit der Abfrage | 1 | 2 | 5 | 10 | 20 | 50 |
|---|---|---|---|---|---|---|
| *R* | 98,6 % | 97,3 % | 94,0 % | 90,0 % | 84,6 % | 76,1 % |

Die Kurve ist eine Potenzfunktion, keine Exponentialfunktion: Sie fällt anfangs schnell
und flacht dann ab. Das passt besser zu echten Daten, weil sich in einem Stapel Karten
mit unterschiedlicher Stabilität mischen.

MacVocTrain zählt *t* in ganzen [Lerntagen](Planung#lerntage). Am Tag einer Abfrage
ist *R* deshalb 100 %.

Umgekehrt ergibt sich der Abstand, nach dem *R* auf die angestrebte Abrufquote *r*
fällt:

```
I(S, r) = S / F · (r ^ (1/C) − 1)
```

Bei *r* = 0,9 ist der Abstand also gleich der Stabilität. Eine höhere Abrufquote macht
die Abstände kürzer, eine niedrigere länger.

## Die erste Abfrage

Eine neue Karte hat noch keinen Lernstand. Ihre erste Bewertung *G* (1 = Nochmal,
2 = Schwer, 3 = Gut, 4 = Leicht) legt beides fest:

```
S0(G) = w[G−1]
D0(G) = w4 − e ^ (w5 · (G − 1)) + 1        (auf 1…10 begrenzt)
```

Mit den Standardgewichten:

| Erste Bewertung | Stabilität | Schwierigkeit |
|---|---|---|
| Nochmal | 0,21 Tage | 6,4 |
| Schwer | 1,29 Tage | 5,1 |
| Gut | 2,31 Tage | 2,1 |
| Leicht | 8,30 Tage | 1,0 |

## Jede weitere Abfrage

### Schwierigkeit

```
ΔD = −w6 · (G − 3)
D' = D + ΔD · (10 − D) / 9
D'' = w7 · D0(Leicht) + (1 − w7) · D'        (auf 1…10 begrenzt)
```

„Gut“ lässt die Schwierigkeit fast gleich, „Nochmal“ und „Schwer“ erhöhen sie, „Leicht“
senkt sie. Der Faktor (10 − *D*) / 9 bremst den Anstieg, je näher *D* an 10 ist, und der
letzte Schritt zieht *D* ein wenig zum Wert einer leichten Karte zurück, damit eine Karte
nicht für immer schwer bleibt.

### Stabilität nach einer gewussten Abfrage

War die Abfrage gewusst (Schwer, Gut oder Leicht) und lag sie an einem späteren Tag als
die vorige, wächst die Stabilität um einen Faktor:

```
S' = S · (1 + e^w8 · (11 − D) · S^(−w9) · (e^((1 − R) · w10) − 1) · h · b)
```

mit *h* = *w15* bei „Schwer“, sonst 1, und *b* = *w16* bei „Leicht“, sonst 1. Daran
lassen sich drei Regeln ablesen:

- **Schwere Karten wachsen langsamer**: der Faktor (11 − *D*).
- **Stabile Karten wachsen relativ langsamer**: der Faktor *S*^(−*w9*).
- **Späte Abfragen bringen mehr**: Je kleiner *R* zum Zeitpunkt der Abfrage war, desto
  größer der Zuwachs. Wer eine Karte weiß, obwohl er sie schon fast vergessen hatte,
  festigt sie stärker als jemand, der sie am Tag danach wiederholt.

### Stabilität nach einem Vergessen

Bei „Nochmal“ fällt die Stabilität, aber nicht auf null:

```
S' = min( w11 · D^(−w12) · ((S + 1)^w13 − 1) · e^((1 − R) · w14),   S / e^(w17 · w18) )
```

Eine Karte, die lange saß, behält nach einem Vergessen mehr Stabilität als eine, die nie
richtig saß. Das ist der wesentliche Unterschied zum Level-System von MacVocTrain 1, das
jede falsche Eingabe auf Level 0 zurücksetzte.

### Abfragen am selben Tag

Liegt die Abfrage am selben Lerntag wie die vorige, etwa bei den
[Lernschritten](Planung#lernschritte) einer neuen Karte, gilt eine eigene Formel:

```
S' = S · e^(w17 · (G − 3 + w18)) · S^(−w19)
```

Bei einer gewussten Abfrage sinkt die Stabilität dabei nicht (der Faktor ist mindestens
1). Mit den Standardgewichten ändert ein zweites „Gut“ am selben Tag die Stabilität einer
neuen Karte kaum: Gedächtnis entsteht vor allem durch Abfragen über mehrere Tage.

## Ein Beispiel

Eine neue Karte, Standardgewichte, angestrebte Abrufquote 90 %, ohne Streuung, jedes Mal
„Gut“:

| Abfrage | Abstand davor | *R* bei der Abfrage | Stabilität danach | Schwierigkeit |
|---|---|---|---|---|
| 1. und 2. (Lernschritte, Tag 0) | – | – | 2,3 Tage | 2,1 |
| 3. | 2 Tage | 91 % | 11,0 Tage | 2,1 |
| 4. | 11 Tage | 90 % | 46 Tage | 2,1 |
| 5. | 46 Tage | 90 % | 163 Tage | 2,1 |
| 6. | 163 Tage | 90 % | 498 Tage | 2,1 |

Nach fünf Tagen mit Abfragen über gut sieben Monate kommt die Karte erst nach mehr als
einem Jahr wieder. Vergisst der Lernende sie bei der 6. Abfrage, fällt ihre Stabilität
auf etwa 9,5 Tage, nicht auf null.

## Die 21 Gewichte

Jeder Stapel startet mit den Standardgewichten von open-spaced-repetition, die aus
Millionen Abfragen vieler Lernender berechnet sind. Ab 400 verwertbaren getippten Abfragen kann die
App eigene Gewichte aus dem Verlauf des Stapels berechnen (Lernoptionen →
Algorithmus-Parameter). Wie das geht, beschreibt
[Parameter-Optimierung](Parameter-Optimierung); die Begründung für
den Swift-Port steht in [ADR 0002](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/docs/adr/0002-optimierer-als-swift-port.md).

| Gewichte | Wirkung |
|---|---|
| *w0*–*w3* | Anfangsstabilität je Bewertung |
| *w4*, *w5* | Anfangsschwierigkeit |
| *w6*, *w7* | Änderung der Schwierigkeit, Rückzug zum Mittelwert |
| *w8*–*w10* | Zuwachs der Stabilität bei gewussten Abfragen |
| *w11*–*w14* | Stabilität nach einem Vergessen |
| *w15*, *w16* | Abschlag für „Schwer“, Bonus für „Leicht“ |
| *w17*–*w19* | Abfragen am selben Tag |
| *w20* | Form der Vergessenskurve |
