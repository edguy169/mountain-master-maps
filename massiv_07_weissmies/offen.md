# Offen und geschätzt: Stück 3.5, Weissmies

Stand 24.12.2026, gebaut im Auftrag G2. `pruefen.py` meldet `FERTIG: ja`, `widerspruch.py` meldet `WIDERSPRUCHSFREI: ja` (Selbsttest 36 von 36). Die Konfig heißt `verfahren/konfig/massiv_305.json`, das Bauprogramm steht in `verfahren/landschaft/g2/`.

## Zahlen

| Was | Wert |
|---|---|
| Fläche des Stücks | 367 km² (Kartenliste 382 km²) |
| Felder | 171.028, davon 153.194 im Gelände und 17.834 in 980 Wandnetzen |
| Nachbarpaare | 491.504 |
| Routen | 12 echte Routen an 3 Bergen, dazu 6 Verweise (leichtester Weg und Abstieg), keine ohne Felder |
| Datenmenge | 46,5 MB |
| Bauzeit | rund 18 Minuten in 4 Einheiten, dazu 1 Minute Zusammensetzen, höchstens 4,1 GB Speicher |
| Nebengipfel | 55 |
| Randfelder | 2.402 |
| Lawinen, Stufe 0 bis 3 | 84,6 / 12,9 / 2,3 / 0,2 % |
| Steinschlag, Stufe 0 bis 3 | 86,5 / 10,0 / 2,5 / 1,0 % |

| Berg | Routen |
|---|---|
| Weissmies | 5 |
| Fletschhorn | 4 |
| Lagginhorn | 3 |

## Ränder

- **Eiger (3.2) und Matterhorn (3.4).** Schließt an beide ohne Lücke an. In der Eiger-Karte sind nur `rand.bin` und `rand.json` nachgetragen (146 Randfelder).

## Lagen berichtigt (Nachtrag vom 24.12.2026)

3 von 12 Routen lagen falsch. Das Fletschhornbiwak stand 1,5 km daneben auf dem Nordostgrat statt am Rand des Rossbodengletschers, dadurch lief der untere Teil des Breitloibgrats falsch. Die Wienerroute am Fletschhorn lief am Nordostgrat statt durch die Nordwand, die Überschreitung vom Fletschhorn zum Lagginhorn (steht bei beiden Bergen, zählt hier einmal) ging am Gipfel des Fletschhorns vorbei. Der Start in Rossboden lag 2 km zu hoch am Gletscher, der Gipfelpunkt des Fletschhorns 90 m daneben. Die anderen Hütten stehen richtig. Alles mit Grund in `verfahren/konfig/massiv_305.json`.

## Geschätzt oder vereinfacht

- **Routen.** 6 belegt, 3 teilweise, 3 geschätzt (Lagginhorn Südgrat, Weissmies Nordwestwand zweimal).
- **Höhen.** Schweiz 2 m, Piemont 5 m, angeglichen.
- **Gestein** und Festigkeit geschätzt.
- **Steinschlag.** Hoch aus der Recherche gilt nur bei brüchigem Fels, in Rinnen oder wo er beschrieben ist. Dadurch zählt er bei 12 statt 17 Abschnitten.
- **Spalten.** Stufe 3 kommt an keinem Hang vor, deshalb gibt es hier keinen gesperrten Eisbruch.
