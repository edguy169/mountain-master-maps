# Offen und geschätzt: Stück 18.1, Wildspitze und Stubaier Alpen

Stand 24.12.2026, erster Bau (Auftrag G4). Beide Prüfungen sagen ja (`FERTIG: ja`, `WIDERSPRUCHSFREI: ja`). Selbsttest: 36 von 36 eingebauten Fehlern gefunden

## Zahlen

| Was | Wert |
|---|---|
| Fläche des Stücks | 1.540 km² (Kartenliste 1.151 km², geschätzt) |
| Felder | 614.301, davon 581.594 im Gelände und 32.707 in 2.311 Wandnetzen |
| Routen | 28 echte Routen an 7 Bergen, dazu 11 Verweise (leichtester Weg und Abstieg), keine ohne Felder |
| Datenmenge | 155,1 MB, 0,101 MB je km² |
| Gelände in Stufen | 80,7 % fein (5 m), 18,5 % mittel (10 m), 0,8 % grob (20 m) |
| Bauzeit | 45 Minuten Rechenzeit in 13 Einheiten |
| Nebengipfel | 328, davon 323 mit Namen |
| Randfelder | 6.599 |

## Routen je Berg

| Berg | Routen |
|---|---|
| Wildspitze | 5 |
| Weißkugel | 5 |
| Similaun | 4 |
| Zuckerhütl | 4 |
| Wilder Freiger | 4 |
| Pflerscher Tribulaun | 3 |
| Schlicker Seespitze | 3 |

Keine Route fiel aus der Karte.

## Gefahren

| Anteil der Felder mit Stufe 0 / 1 / 2 / 3 | |
|---|---|
| Lawinen | 77,2 % / 19,2 % / 3,0 % / 0,5 % |
| Steinschlag | 72,0 % / 18,5 % / 6,9 % / 2,6 % |
| Eisschlag | 99,9 % / 0,1 % / 0,0 % / 0,0 % |
| Spalten | 99,9 % / 0,1 % / 0,0 % / 0,0 % |

- **Spalten** sind überall aus der gemessenen Fließgeschwindigkeit der Gletscher gerechnet.
- **Gletscherstand.** Die Umrisse stammen aus dem weltweiten Verzeichnis (um 2003), das Eis ist heute kleiner. Das Satellitenbild ist neuer, an den Zungen kann deshalb Fels zu sehen sein, wo die Karte Eis hat.
- **Pflerscher Tribulaun.** Auf dem Normalweg haben zwei Drittel der Felder hohen Steinschlag (Stufe 2 oder 3). Die Recherche nennt den Fels brüchig bis sehr brüchig, der Weg läuft unter steilen Wänden in einer Schlucht.

## Geschätzt oder vereinfacht

- **Wegpunkte.** 141 Orte und Wegpunkte liegen auf ihrer wahren Stelle (Hütten, Scharten und Gipfel aus OpenStreetMap, der Rest nach Höhe und Laserscan), mit Grund in der Konfig. Kein Wegpunkt musste danach noch gerückt werden. Das Gelände ist dabei nie geändert worden.
- **Wandwerte aus echten Routen.** An einer Wand gilt der Wert einer echten Route statt der Schätzung nach der Steilheit, mit Grund in der Konfig.
- **Flaches Gelände in schweren Abschnitten.** Wo eine Route am Anfang oder Ende über flaches Gelände führt, steht ein eigener kurzer Abschnitt ohne Schwierigkeit.
- **Griffe und Schwierigkeit abseits der Routen** kommen aus Steilheit und Gestein, wie bei allen Karten.
- **Höhen.** Österreich hat neuere Messungen (Laserscan auf 1 m), Südtirol ältere (um 2005, auf 2,5 m). An der Staatsgrenze gehen beide auf 200 m weich ineinander über. Der Similaun ist im Modell 11 m niedriger als in der Liste, vermutlich weil das Firn am Gipfel geschrumpft ist.
- **Rand zu 18.2.** Die Grenze läuft im Wipptal und über den Brenner. An den gemeinsamen Punkten stehen in beiden Karten dieselben Höhen, die Randfelder kennen ihr Gegenüber.
- **Gestein** kommt aus einer groben Weltkarte der Geologie. Tribulaun und Kalkkögel sind von Hand als Dolomit eingetragen, mit Quelle.
- **Wilder Freiger, Südostgrat.** Das flache Firnfeld ist im Modell Gehgelände, der Wert im Eis ist deshalb 0 statt 1.
- **Lagen berichtigt (Nachtrag vom 24.12.2026).** Von 166 Wegpunkten lagen 104 in der Recherche mehr als 150 m daneben, von 13 Hütten 12. Der Südostgrat am Wilden Freiger lag dort auf der falschen Seite. Die Recherche selbst ist unverändert. Nachgesehen mit `lagepruefung.py`: Alle Hütten stehen jetzt höchstens 1 m neben der Landkarte, alle Routen liegen auf der Seite, die ihr Name nennt.
- **Steinschlag aus der Recherche** gilt nur, wo der Fels brüchig heißt oder die Stelle eine Rinne ist. Eine eigens beschriebene Gefahr nennt die Recherche sonst nirgends. An 12 von 29 Abschnitten zählt deshalb die Rechnung aus dem Gelände.
- **Wanderwege auf Gletschern.** 616 Wegfelder liegen auf Eis (Spuren aus der Landkarte). Das nimmt das gemeinsame Bauprogramm nach dem Nachtrag bei der Nachprüfung aller Karten heraus.
