Jeder Stapel startet mit den Standardgewichten von open-spaced-repetition (siehe
[FSRS-6](FSRS-6#die-21-gewichte)). Hat der Lernende genug Abfragen gesammelt, berechnet
die Mac-App aus dem Verlauf des Stapels eigene Gewichte. Sie passen zu seinem Gedächtnis:
Bei gleicher angestrebter Abrufquote brauchen die Karten weniger Abfragen.

Der Optimierer ist ein Swift-Port von
[fsrs-rs](https://github.com/open-spaced-repetition/fsrs-rs) 6.6.2, dem Optimierer, den
auch Anki benutzt. Er übernimmt dessen Hyperparameter und rechnet die Gradienten wie
fsrs-rs von Hand aus, ohne Framework und ohne Abhängigkeit. Warum ein Port und kein
Anbinden von fsrs-rs, und wo der Port abweicht (doppelte Genauigkeit, eigener
Zufallsgenerator, Lerntage), steht in
[ADR 0002](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/docs/adr/0002-optimierer-als-swift-port.md).

Code: [`FSRSOptimizer`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Packages/VocabCore/Sources/VocabCore/Optimization/FSRSOptimizer.swift), [`FSRSGradient`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Packages/VocabCore/Sources/VocabCore/Optimization/FSRSGradient.swift), [`InitialStability`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Packages/VocabCore/Sources/VocabCore/Optimization/InitialStability.swift) und [`TrainingItem`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/Packages/VocabCore/Sources/VocabCore/Optimization/TrainingItem.swift) in
[`Packages/VocabCore/Sources/VocabCore/Optimization/`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/tree/main/Packages/VocabCore/Sources/VocabCore/Optimization); die Oberfläche in
[`MacVocTrainNg/Views/ParametersSection.swift`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/MacVocTrainNg/Views/ParametersSection.swift).

## Berechnen und übernehmen

Die Gewichte stehen in den Lernoptionen des Stapels (Menü Lernen → Lernoptionen …,
Abschnitt *Algorithmus-Parameter*). Nur die Mac-App bietet das an; die iPhone-App plant
mit den Gewichten, die im Stapel stehen.

1. Der Abschnitt zeigt, ob die aktuellen Parameter *Standard* oder *Angepasst* sind,
   und zählt die verwertbaren Abfragen. Unter 400 steht dort etwa „250 / 400“.
2. Ab 400 erscheint *Aus dem Verlauf berechnen*. Die Berechnung läuft im Hintergrund
   mit einem Fortschrittsbalken; *Abbrechen* oder das Schließen der Lernoptionen bricht
   sie ab.
3. Danach vergleicht eine Tabelle die aktuellen und die neuen Gewichte (siehe
   [Bewertung](#bewertung)).
4. Sagen die neuen besser voraus, übernimmt *Neue Parameter übernehmen* sie in die
   Lernoptionen. Sonst steht dort „Die aktuellen Parameter sagen deine Abfragen schon
   am besten voraus.“
5. Wirksam werden sie erst mit *Sichern*. Die Änderung lässt sich wie jede Änderung der
   Lernoptionen mit ⌘Z zurücknehmen.

Beim Sichern rechnet die App Stabilität und Schwierigkeit jeder Karte mit den neuen
Gewichten aus ihrem Verlauf neu; Phase und Fälligkeit bleiben, die neuen Abstände gelten
ab der nächsten Abfrage (siehe [Planung](Planung#neue-parameter)).

*Algorithmus-Parameter zurücksetzen* (nur bei angepassten Parametern) und *Standardwerte*
setzen die Gewichte auf die Standardwerte zurück. Auch das rechnet beim Sichern den
Lernstand aus dem Verlauf neu.

## Welche Abfragen zählen

Der Optimierer lernt, für eine Abfrage vorherzusagen, ob der Lernende die Karte wusste.
Ein **Lernbeispiel** ist eine Abfrage samt allen Abfragen derselben Karte davor. Die
letzte Abfrage ist das Ziel der Vorhersage, die übrigen sind die Vorgeschichte.

Ziel wird jede Abfrage, die

- **getippt** ist: Nach dem Aufdecken bewertet man sich zu optimistisch. Aufgedeckte
  Abfragen zählen nur in der Vorgeschichte, gedämpft wie beim Bewerten (siehe
  [Planung](Planung#aufgedeckte-abfragen)).
- **an einem späteren Lerntag** als die vorige Abfrage derselben Karte lag. Abfragen am
  selben Tag, etwa die [Lernschritte](Planung#lernschritte), gehen nur in die
  Vorgeschichte ein.
- **zu einer Karte mit vollständigem Verlauf** gehört: Der Verlauf hat so viele Einträge,
  wie der Lernstand Abfragen zählt. Karten, deren Verlauf erst später beginnt, zählen
  nicht mit.

Diese Ziele sind die *verwertbaren Abfragen* in den Lernoptionen. Die Lernbeispiele sind
nach dem Zeitpunkt ihres Ziels geordnet, das älteste zuerst.

Die Grenze von 400 setzt die App. fsrs-rs selbst trainiert schon ab 64 Beispielen, die
Empfehlung von open-spaced-repetition lautet aber einige hundert Abfragen.

## Ablauf der Berechnung

### Ausreißer verwerfen

Lernbeispiele, deren Ziel die erste Abfrage an einem späteren Lerntag ist, gruppiert der
Optimierer nach der ersten Bewertung der Karte und den Tagen bis zu diesem Ziel. Je
Bewertung fallen die kleinsten Gruppen weg, bis 5 % der Beispiele (mindestens 20) weg
sind, dazu Gruppen mit weniger als 6 Beispielen oder mehr als 100 Tagen (365 nach
„Leicht“). Spätere Lernbeispiele einer Karte fallen mit, wenn ihre erste Abfrage an einem
späteren Tag in eine verworfene Gruppe gehört.

### Anfangsstabilität vortrainieren

Die Gewichte *w0*–*w3*, die Anfangsstabilität je erster Bewertung, passt der Optimierer
vorab an. Für jede erste Bewertung sucht er die Stabilität, deren Vergessenskurve am
besten erklärt, wie oft die Karte bei ihrer ersten Abfrage an einem späteren Lerntag
gewusst wurde:

- Die Quote je Abstand wird zur mittleren Quote aller Beispiele hin geglättet.
- Gesucht wird zwischen 0,001 und 100 Tagen, mit einer kleinen Strafe für den Abstand zum
  Standardwert.
- Danach müssen die vier Werte mit der Bewertung wachsen. Von zwei Werten in falscher
  Reihenfolge gewinnt der mit mehr Daten.
- Fehlen Bewertungen, ergänzt der Optimierer sie geometrisch aus den vorhandenen, mit den
  Verhältnissen von fsrs-rs.

Mit weniger als 8 Beispielen bleibt es bei den Standardgewichten, mit weniger als 64 bei
diesem Schritt: Nur *w0*–*w3* ändern sich.

### Trainieren

Ab da trainiert der Optimierer alle 21 Gewichte, ausgehend von den vortrainierten
Anfangsstabilitäten und den Standardwerten für den Rest.

- **Verlust**: die gewichtete Kreuzentropie zwischen vorhergesagter
  Abrufwahrscheinlichkeit *R* und dem Ergebnis *y* (1 = gewusst, 0 = Nochmal):

  ```
  L = −Σ g · (y · ln R + (1 − y) · ln(1 − R))
  ```

  *R* wird vorher auf 10⁻⁷ … 1 − 10⁻⁷ begrenzt.
- **Neuere zählen mehr**: Das Gewicht *g* steigt vom ältesten zum neuesten Lernbeispiel
  von 0,25 auf 1, mit der dritten Potenz:

  ```
  g = 0,25 + 0,75 · (i / (n − 1))³
  ```

- **Vorhersage**: Der Optimierer spielt die Vorgeschichte mit den Formeln von
  [FSRS-6](FSRS-6) durch, die Dämpfung aufgedeckter Abfragen eingeschlossen, und
  berechnet *R* für das Ziel. Den Gradienten leitet er von Hand durch dieselben Schritte
  zurück.
- **Zu den Startwerten hin**: Ein L2-Term zieht jedes Gewicht zu seinem Startwert
  zurück, umso stärker, je weniger dieses Gewicht zwischen Lernenden streut.
- **Adam** mit β = (0,9; 0,999), Lernrate 0,04, die mit einer Kosinuskurve auf 0 sinkt.
- **5 Epochen, Batches zu 512.** Die Lernbeispiele sind nach Länge der Vorgeschichte in
  Batches geteilt; deren Reihenfolge mischt jede Epoche neu, mit festem Startwert. Zwei
  Berechnungen auf denselben Daten ergeben also dieselben Gewichte. Beispiele mit mehr
  als 256 Abfragen bleiben beim Training außen vor.
- **Grenzen**: Nach jedem Schritt kommt jedes Gewicht in seinen Bereich, die Grenzen von
  fsrs-rs. Braucht der Stapel mehr als einen Lernschritt, sinkt die Obergrenze von *w17*
  und *w18*, damit eine Karte nach einem Vergessen und ihren Lernschritten am selben Tag
  nicht stabiler ist als davor.

Zum Schluss glättet der Optimierer *w0*–*w3* noch einmal wie beim Vortrainieren.

## Bewertung

Wie gut Gewichte vorhersagen, misst der Optimierer auf allen Lernbeispielen, mit den
Gewichten nach Alter wie beim Training. Kleiner ist besser.

- **Log-Loss**: die mittlere Kreuzentropie der Vorhersagen, wie der Verlust oben.
- **Vorhersagefehler**: RMSE(bins) wie in FSRS. Die Abfragen werden nach Abstand, Zahl
  der früheren Abfragen an späteren Tagen und Zahl der Vergessen grob logarithmisch in
  Gruppen geteilt. Je Gruppe zählt der Unterschied zwischen vorhergesagter und
  tatsächlicher Quote der gewussten Abfragen.

Die App zeigt beide Werte für die aktuellen und die neuen Gewichte. Ob die neuen besser
sind, entscheidet der Log-Loss.

Ein Test vergleicht den Port mit fsrs-rs: die Bewertung und das Training mit einem
einzigen Batch auf wenige Stellen genau, das Training mit Batches zu 512 über die Güte der
Vorhersage. [`Tools/fsrs-reference`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/tree/main/Tools/fsrs-reference) erzeugt die Vergleichswerte.
