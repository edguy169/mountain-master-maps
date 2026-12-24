# Offen und geschätzt: Stück 18.2, Großglockner und Zillertaler Alpen

Stand 24.12.2026, erster Bau (Auftrag G4). Beide Prüfungen sagen ja (`FERTIG: ja`, `WIDERSPRUCHSFREI: ja`). Selbsttest: 36 von 36 eingebauten Fehlern gefunden

## Zahlen

| Was | Wert |
|---|---|
| Fläche des Stücks | 1.790 km² (Kartenliste 1.476 km², geschätzt) |
| Felder | 784.808, davon 707.013 im Gelände und 77.795 in 4.809 Wandnetzen |
| Routen | 32 echte Routen an 8 Bergen, dazu 16 Verweise (leichtester Weg und Abstieg), keine ohne Felder |
| Datenmenge | 203,6 MB, 0,114 MB je km² |
| Gelände in Stufen | 82,1 % fein (5 m), 17,2 % mittel (10 m), 0,8 % grob (20 m) |
| Bauzeit | 70 Minuten Rechenzeit in 23 Einheiten |
| Nebengipfel | 400, davon 391 mit Namen |
| Randfelder | 7.394 |

## Routen je Berg

| Berg | Routen |
|---|---|
| Großglockner | 8 |
| Kleinglockner | 3 |
| Großvenediger | 6 |
| Großes Wiesbachhorn | 3 |
| Hochfeiler | 2 |
| Großer Möseler | 5 |
| Olperer | 2 |
| Hochgall | 3 |

Keine Route fiel aus der Karte.

## Gefahren

| Anteil der Felder mit Stufe 0 / 1 / 2 / 3 | |
|---|---|
| Lawinen | 77,7 % / 18,5 % / 3,3 % / 0,6 % |
| Steinschlag | 72,8 % / 18,1 % / 6,6 % / 2,5 % |
| Eisschlag | 99,6 % / 0,3 % / 0,2 % / 0,0 % |
| Spalten | 99,9 % / 0,1 % / 0,0 % / 0,0 % |

- **Spalten** sind überall aus der gemessenen Fließgeschwindigkeit der Gletscher gerechnet.
- **Gletscherstand.** Die Umrisse stammen aus dem weltweiten Verzeichnis (um 2003), das Eis ist heute kleiner. Das Satellitenbild ist neuer, an den Zungen kann deshalb Fels zu sehen sein, wo die Karte Eis hat.

## Geschätzt oder vereinfacht

- **Wegpunkte.** 154 Orte und Wegpunkte liegen auf ihrer wahren Stelle (Hütten, Scharten und Gipfel aus OpenStreetMap, der Rest nach Höhe und Laserscan), mit Grund in der Konfig. Kein Wegpunkt musste danach noch gerückt werden. Das Gelände ist dabei nie geändert worden.
- **Linie nach dem Gelände.** Bei diesen Routen passte die gerade Linie zwischen den Wegpunkten nicht zum Gelände, sie folgen dem leichtesten Weg von Wegpunkt zu Wegpunkt: Nordwand.
- **Wandwerte aus echten Routen.** An einer Wand gilt der Wert einer echten Route statt der Schätzung nach der Steilheit, mit Grund in der Konfig.
- **Flaches Gelände in schweren Abschnitten.** Wo eine Route am Anfang oder Ende über flaches Gelände führt, steht ein eigener kurzer Abschnitt ohne Schwierigkeit.
- **Griffe und Schwierigkeit abseits der Routen** kommen aus Steilheit und Gestein, wie bei allen Karten.
- **Größe.** Das Stück ist größer als die Regel von 1.600 km². Glockner, Venediger, Hochgall und die Zillertaler Alpen liegen weit auseinander, kleiner ginge es nur mit einer Teilung in zwei Karten. Weggelassen sind schon die Lasörlinggruppe und der Rücken nördlich vom Hochtenn, dort liegt kein Ziel.
- **Höhen.** Österreich hat neuere Messungen (Laserscan auf 1 m), Südtirol ältere (um 2005, auf 2,5 m). An der Staatsgrenze gehen beide auf 200 m weich ineinander über, eine Stufe ist nicht messbar. Auf den Südtiroler Gletschern liegt das Eis deshalb höher als heute.
- **Gestein** kommt aus einer groben Weltkarte der Geologie. Den Gipfelaufbau des Großglockners und einige bekannte Berge hat die Konfig von Hand, mit Quelle.
- **Vergleichsrouten.** Stüdlgrat (Fels 4) und Pallavicinirinne (Fels 3, Eis 4) haben die Werte aus der Vergleichstabelle im Konzept.
- **Weg nach dem Gelände.** Die Route durch die Nordwand des Hochfeilers steigt vom Furtschaglhaus erst rund 270 m ab, weil der Gletscherbach dort quert.
- **Lagen berichtigt (Nachtrag vom 24.12.2026).** Von 193 Wegpunkten lagen 98 in der Recherche mehr als 150 m daneben, von 14 Hütten 12. Die Recherche selbst ist unverändert. Nachgesehen mit `lagepruefung.py`: Alle Hütten stehen jetzt höchstens 1 m neben der Landkarte, alle Routen liegen auf der Seite, die ihr Name nennt.
- **Steinschlag aus der Recherche** gilt nur, wo der Fels brüchig heißt oder die Stelle eine Rinne ist. Eine eigens beschriebene Gefahr nennt die Recherche sonst nirgends. An 15 von 26 Abschnitten zählt deshalb die Rechnung aus dem Gelände.
- **Wanderwege auf Gletschern.** 429 Wegfelder liegen auf Eis (Spuren aus der Landkarte). Das nimmt das gemeinsame Bauprogramm nach dem Nachtrag bei der Nachprüfung aller Karten heraus.
