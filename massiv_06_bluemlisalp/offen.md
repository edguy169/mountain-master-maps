# Offen und geschätzt: Stück 3.3, Blüemlisalp, Balmhorn und Wildstrubel

Stand 24.12.2026, gebaut im Auftrag G3. `pruefen.py` meldet `FERTIG: ja`, `widerspruch.py` meldet `WIDERSPRUCHSFREI: ja` (Selbsttest 36 von 36). Die Konfig heißt `verfahren/konfig/massiv_303.json`, das Bauprogramm steht in `verfahren/landschaft/g3/`.

## Zahlen

| Was | Wert |
|---|---|
| Fläche des Stücks | 998 km² (Kartenliste 521 km²) |
| Felder | 451.921, davon 389.554 im Gelände und 62.367 in 2.366 Wandnetzen |
| Nachbarpaare | 1.300.142 |
| Routen | 25 echte Routen an 7 Bergen, dazu 13 Verweise (leichtester Weg und Abstieg), keine ohne Felder |
| Datenmenge | 116,9 MB |
| Bauzeit | rund 41 Minuten Rechenzeit in 15 Einheiten, dazu 1 Minute Zusammensetzen |
| Nebengipfel | 133, davon 127 mit Namen |
| Randfelder | 3.436, davon 1.062 am Eiger |

| Berg | Routen |
|---|---|
| Blüemlisalphorn | 5 |
| Doldenhorn | 5 |
| Wildstrubel | 4 |
| Wildhorn | 3 |
| Altels | 3 |
| Rinderhorn | 3 |
| Balmhorn | 2 |

## Rand zur Eiger-Karte (3.2)

- Die Karte schließt Punkt für Punkt an den Eiger an. Kein Punkt fehlt, keiner gehört zu beiden. Im Randstreifen gelten die gespeicherten Höhen der Eiger-Karte.
- Jedes Randfeld kennt sein Feld auf der anderen Seite. In der Eiger-Karte sind dafür `rand.bin` und `rand.json` nachgetragen (1.099 Felder), sonst ist dort nichts geändert.

## Geschätzt oder vereinfacht

- **Größe.** Die Grenze läuft wie beim Eiger in den Tälern. Dadurch ist das Stück fast doppelt so groß wie in der Kartenliste.
- **Routen.** Alle Lagen der Wegpunkte sind geschätzt. Am Doldenhorn (Galletgrat, Ostgrat, Nordwand, Doldorphin) und am Blüemlisalphorn (Südwestgrat, Überschreitung, Westflanke) lagen sie neben dem Gelände und sind neu gesetzt. Die Gründe stehen in der Konfig und bei der Route unter `offen`. Fünf Routen sind Stufe C, dort ist auch der Verlauf geschätzt.
- **Westflanke am Blüemlisalphorn.** Die Linie geht von der Hütte gerade über den Gletscher. Eine Beschreibung des Zustiegs gibt es nicht.
- **Gestein.** Überall Kalk mit Festigkeit 2 geschätzt. Schiefer und Flysch in den Tälern sind nicht unterschieden.
- **Gletscher.** Umrisse aus dem Gletscherarchiv, Eis unter 2.900 m, Firn darüber.
- **Wiese.** An einzelnen Graten um 2.700 m steht noch Wiese, weil der Fels im Bild grün schimmert.
- **Lawinen und Steinschlag.** Lawinen 85,7 / 11,7 / 2,2 / 0,4 % (Stufe 0 bis 3), Steinschlag 68,4 / 18,7 / 8,6 / 4,3 %. Die Normalwege am Wildhorn und Wildstrubel sind praktisch gefahrlos.
- **Namen der Wände.** Selbst gefundene Wände heißen nach dem nächsten Ziel und der Himmelsrichtung, sonst nach der Richtung mit Nummer.
