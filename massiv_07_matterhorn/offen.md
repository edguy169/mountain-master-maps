# Offen und geschätzt: Stück 3.4, Matterhorn und Walliser Alpen

Stand 24.12.2026, gebaut im Auftrag G2. `pruefen.py` meldet `FERTIG: ja`, `widerspruch.py` meldet `WIDERSPRUCHSFREI: ja` (Selbsttest 37 von 37). Die Konfig heißt `verfahren/konfig/massiv_07.json`, das Bauprogramm steht in `verfahren/landschaft/g2/`.

## Zahlen

| Was | Wert |
|---|---|
| Fläche des Stücks | 1.606 km² (Kartenliste 1.338 km²) |
| Felder | 726.132, davon 613.987 im Gelände und 112.145 in 5.457 Wandnetzen |
| Nachbarpaare | 2.107.212 |
| Routen | 170 echte Routen an 44 Bergen, dazu 81 Verweise (leichtester Weg und Abstieg), keine ohne Felder |
| Datenmenge | 182,9 MB |
| Bauzeit | rund 79 Minuten in 24 Einheiten, dazu rund 2 Minuten Zusammensetzen, höchstens 4,7 GB Speicher |
| Nebengipfel | 304 |
| Randfelder | 4.248 |
| Lawinen, Stufe 0 bis 3 | 77,5 / 18,4 / 3,4 / 0,7 % |
| Steinschlag, Stufe 0 bis 3 | 83,2 / 12,4 / 3,2 / 1,2 % |

| Berg | Routen |
|---|---|
| Matterhorn | 26 |
| Dent Blanche | 10 |
| Weisshorn | 7 |
| Liskamm | 6 |
| Breithorn | 6 |
| Dent d'Hérens | 6 |
| Dufourspitze (Monte Rosa) | 5 |
| Täschhorn | 5 |
| La Ruinette | 5 |
| Mont Blanc de Cheilon | 5 |
| Mont Collon | 5 |
| Besso | 5 |
| Pollux | 4 |
| Signalkuppe / Punta Gnifetti | 4 |
| Castor | 4 |
| Strahlhorn | 4 |
| Parrotspitze | 3 |
| Dom | 3 |
| Lenzspitze | 3 |
| Grand Cornier | 3 |
| L'Évêque | 3 |
| Pigne d'Arolla | 3 |
| Aiguille de la Tsa | 3 |
| Ober Gabelhorn | 3 |
| Zinalrothorn | 3 |
| Alphubel | 3 |
| Rimpfischhorn | 3 |
| Bishorn | 3 |
| Punta Giordani | 2 |
| Ludwigshöhe | 2 |
| Nordend (Monte Rosa) | 2 |
| Vincent Pyramid | 2 |
| Zumsteinspitze (Monte Rosa) | 2 |
| Dürrenhorn / Dirruhorn | 2 |
| Hohberghorn | 2 |
| Nadelhorn | 2 |
| Stecknadelhorn | 2 |
| Östliches Breithorn | 2 |
| Allalinhorn | 2 |
| Schwarzhorn (Corno Nero) | 1 |
| Breithorn Mittelgipfel | 1 |
| Breithorn, Gendarm | 1 |
| Breithorn, Roccia Nera | 1 |
| Liskamm Westgipfel | 1 |

## Ränder

- **Mont Blanc (3.1).** Seine Grenze gilt, die Höhen gehen über 150 m weich in seine über. In der Mont-Blanc-Karte sind nur `rand.bin` und `rand.json` nachgetragen (487 Randfelder).
- **Weissmies (3.5).** Schließt ohne Lücke an, 587 Randfelder kennen ihr Gegenüber.

## Lagen berichtigt (Nachtrag vom 24.12.2026)

33 von 170 Routen lagen auf der falschen Seite oder am falschen Grat und sind neu gesetzt. Die Recherche ist unverändert, die Lagen stehen mit Grund in `verfahren/konfig/massiv_07.json`, die gerechneten Punkte in `verfahren/landschaft/g2/wegpunkte_07.json`.

- Dent Blanche (Merci, Westgrat), Dent d'Hérens (Tiefmattengrat, Petit Lumignon, Ammazza Geko, Bon Noel, Nordwand), Dom (Nordflanke), Hohberghorn (Nordwand), Lenzspitze (Dreieselswand), Pollux (Südwestgrat)
- La Ruinette (Südostgrat, Nordwest-Eiswand, Westroute), Mont Blanc de Cheilon (Jenkins-Grat), Pigne d'Arolla (Nordwand), Mont Collon (Südostsporn), Aiguille de la Tsa (alle drei)
- Besso (Nordwestcouloir, Nordwestpfeiler, Nordnordwestgrat, Südwestgrat), Bishorn (Südwestgrat, Nordostwand), Zinalrothorn (Rothorngrat, Nordgrat), Ober Gabelhorn (Nordwand), Alphubel (Rotgrat), Rimpfischhorn (Westflanke), Matterhorn (Machetto-Route), Breithorn (halbe Überschreitung)

Elf Hütten und Stationen standen 230 bis 1.290 m daneben und sind nach OpenStreetMap gesetzt: Arbenbiwak, Bergstation Mittelallalin, Biwak Giordano, Resegotti-Biwak, Capanna Gugliermina, Bivacco Rossi e Volante, Bossi-Biwak, Mischabeljoch-Biwak, Fluhalp, Längflue, Bergstation Punta Indren. Dazu sind die Gipfelpunkte von Besso, Weisshorn, Vincent Pyramid, Pollux, Corno Nero, Östlichem Breithorn und L'Évêque berichtigt.

## Geschätzt oder vereinfacht

- **Routen.** 28 belegt (Stufe A), 85 teilweise (B), 57 geschätzt (C). Bei Stufe C ist oft nur der Name belegt, der Verlauf ist eine Skizze auf der richtigen Seite.
- **Nebeneinander liegende Routen.** In der Nordwand und an der Zmuttnase laufen viele Routen über dieselben oder benachbarte Felder, weil ihre Linien nicht überliefert sind.
- **Schmid-Route.** Der schwerste Abschnitt hat Eis 6 bekommen, wie der Vergleich im Konzept verlangt.
- **Tiefmattengrat an der Dent d'Hérens.** Der Zustieg läuft über den Gletscher, auf den Grat kommt die Linie erst oberhalb des Roten Gendarmen.
- **Bishorn, Südwestgrat.** Die Recherche nennt das Weisshornjoch mit 3.550 m, die Landkarte mit 4.061 m. Gebaut ist der Grat ab 3.550 m auf der Westseite.
- **Abseilen am Breithorn.** Wo Anfang und Ende einer Abseilstelle nicht übereinander liegen, wird in der Karte abgeklettert.
- **Höhen.** Schweiz und Aostatal 2 m, Piemont 5 m, angeglichen. Am Rand zum Mont Blanc gelten dessen Höhen. Gipfel sind bis 8 m zu niedrig, weil das Gitter 5 m weit ist.
- **Gestein.** Nach der bekannten Gliederung je Berg geschätzt.
- **Eisbrüche** sind auf der ganzen Breite schwer (Eis 3), wie am Everest.
- **Steinschlag.** Hoch aus der Recherche gilt nur bei brüchigem Fels, in Rinnen oder wo er beschrieben ist. Dadurch zählt er bei 126 statt 156 Abschnitten.
