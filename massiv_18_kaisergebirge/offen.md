# Offen und geschätzt: Stück 15.1, Kaisergebirge

Stand 24.12.2026. Beide Prüfungen sagen ja (`FERTIG: ja`, `WIDERSPRUCHSFREI: ja`). Selbsttest: 36 von 36 eingebauten Fehlern gefunden

| Was | Wert |
|---|---|
| Fläche | 155,2 km² |
| Felder | 84.419, davon 69.783 im Gelände |
| Routen | 85 mit eigener Linie, dazu 7 Verweise |
| Nebengipfel | 49 |
| Datenmenge | 22,9 MB |

## Routen je Berg

| Berg | Routen |
|---|---|
| Bauernpredigtstuhl | 8 |
| Fleischbank | 33 |
| Kleine Halt | 12 |
| Predigtstuhl | 19 |
| Totenkirchl | 13 |

## Gefahren, Anteil der Felder mit Stufe 0 / 1 / 2 / 3

| | |
|---|---|
| Lawinen | 94,1 % / 4,9 % / 0,9 % / 0,1 % |
| Steinschlag | 86,5 % / 9,8 % / 2,8 % / 0,9 % |
| Eisschlag | 100,0 % / 0,0 % / 0,0 % / 0,0 % |

## Geschätzt oder vereinfacht

- **Höhen.** ALS-DTM, Bundesamt für Eich- und Vermessungswesen (1 m) 100 %, DGM1, Bayerische Vermessungsverwaltung (1 m) 0 %.
- **Gipfel gerückt.** Kleine Halt (auf die höchste Stelle der gemessenen Höhen gerückt, 56 m neben der Kartenliste).
- **Wegpunkte.** Die Linien sind von Hand auf Wege der Landkarte und das Gelände gelegt (konfig/lage_15_1.json). Die Recherche selbst ist unverändert.
- **Eigene Linie daneben**, weil sie im Modell auf einer anderen Route lag: Gral, Südwestschlucht, Phantom.
- Gestein Wettersteinkalk, meist fest (Stufe 1). Der Kaiser besteht vor allem aus Wettersteinkalk, jüngerer Dolomit liegt in den Talmulden (austria-forum.org/af/AustriaWiki/Kaisergebirge, Recherche je Berg nach thecrag.com). Der Dolomit der Mulden ist nicht eigens eingetragen, das ist eine Annahme.
- Baumgrenze 1650 m und Latschen bis rund 2000 m sind Annahmen nach der Lage am Alpennordrand, eine Quelle mit Zahlen war nicht zu finden.
- Schneegrenze 2750 m ist nach der geografischen Breite geschätzt. Im Kaiser liegt nur der kleine Firnfleck Schneeloch zwischen Fleischbank und Totenkirchl (austria-forum.org).
- Grenze von Hand als Tallinie um den ganzen Wilden Kaiser mit dem Kamm von Stripsenkopf und Feldberg, 155 km² statt 146 km² der Liste. Die selbst gerechnete Grenze schnitt den Hauptkamm in 2266 m Höhe durch.
- Lagen aller Routen neu gesetzt. Führerweg, Herrweg, Kaiserschützensteig, Scharten und Hütten nach OpenStreetMap, Wandrouten auf die richtige Wand im 1-m-Geländemodell. Die Reihenfolge der Routen nebeneinander in Fleischbank-Ostwand, Predigtstuhl-Westwand, Totenkirchl-Westwand und Kleine-Halt-Nordwestwand ist nach den bekannten klassischen Linien geschätzt, die neuen Sportkletterrouten sind dazwischen verteilt.
- Bauernpredigtstuhl: Der Turm ist im Geländemodell 2110 m hoch (amtlich 2119 m), 50 m östlich steigt der Kamm zur Nördlichen Törlspitze höher an. Der Gipfel bleibt deshalb fest auf dem Turm (suche_m 0), sonst rückt das Programm ihn auf den Kamm.
