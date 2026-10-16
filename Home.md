Dieses Wiki erklärt, wie man mit MacVocTrain lernt und wie die App entscheidet, wann
eine Karte wiederkommt. Die Begriffe sind die aus dem Glossar in
[`GLOSSARY.md`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/GLOSSARY.md); Begründungen für Entscheidungen stehen in den
[ADRs](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/tree/main/docs/adr). Installation, Bauen und Dateiformat beschreibt das
[README](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/blob/main/README.md).

MacVocTrain gibt es als Mac-App, in der man Stapel anlegt, Karten bearbeitet und mit
getippter Eingabe lernt, und als iPhone-App *VocTrain*, die nur lernt: Sie deckt die
Antwort auf, und man bewertet sich selbst. Beide planen mit FSRS-6 und führen ihre
Abfragen über iCloud Drive zusammen.

## Anwendung

- [Stapel und Karten](Stapel-und-Karten): anlegen, bearbeiten, importieren und
  exportieren, Lernoptionen und Einstellungen
- [Lernen auf dem Mac](Lernen-auf-dem-Mac): mit getippter Eingabe
- [Lernen auf dem iPhone](Lernen-auf-dem-iPhone): mit aufgedeckter Antwort
- [Statistik und Reifegrad](Statistik-und-Reifegrad): Kennzahlen, Fortschritt und
  kommende Abfragen
- [Mac und iPhone über iCloud Drive](Mac-und-iPhone-über-iCloud-Drive): einrichten, und
  was bei Änderungen auf dem anderen Gerät passiert

## Algorithmen

- [FSRS-6](FSRS-6): das Speichermodell, Stabilität, Schwierigkeit und
  Abrufwahrscheinlichkeit
- [Planung](Planung): Phasen, Lernschritte, Lerntage, Abstände und Streuung
- [Eingabeprüfung](Eingabeprüfung): Alternativen, Tippfehler und die vorgeschlagene
  Bewertung
- [Sitzung](Sitzung): welche Karten eine Lernsitzung abfragt, in welcher Reihenfolge,
  und das Üben der Fehler
- [Parameter-Optimierung](Parameter-Optimierung): eigene FSRS-Gewichte aus dem Verlauf
- [Zusammenführen](Zusammenführen): wie aus zwei Fassungen eines Stapels eine wird

## Entwicklung

- [Architektur](Architektur): Schichten, Dokument, Dateiformat, Tests und CI

## Wo der Code liegt

Alles Fachliche steckt im Swift Package [`Packages/VocabCore`](https://github.com/Fluch-IT-Consulting/MacVocTrainNg/tree/main/Packages/VocabCore), ohne UI und ohne
Plattformabhängigkeit. Die Seiten unter *Algorithmen* nennen jeweils die Typen, in denen
das Beschriebene umgesetzt ist; die Doku-Kommentare dort gehen weiter ins Detail.
