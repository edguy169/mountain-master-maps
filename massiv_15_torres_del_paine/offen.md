# Torres del Paine (Nr. 15), was geschätzt ist und was fehlt

Stand 24.12.2026. Gebaut mit `verfahren/landschaft/patagonien/`. 102.324 Felder, alle 71 Einträge der Recherche sind drin (57 Routen mit eigener Linie, 14 Verweise auf eine Route).

## Stand der Prüfungen
- `pruefen.py 15` meldet `FERTIG: ja`, `widerspruch.py 15` meldet `WIDERSPRUCHSFREI: ja`, Selbsttest 36 von 36.
- Hinweise, keine Fehler. 8 Felder, deren Nachbarn alle viel leichter oder schwerer sind, 127 seltene Kombinationen, 2 Routen gehen unterwegs bergab (223 und 155 m).

## Gemessen oder belegt
- Gelände abseits der Türme aus Copernicus (ein Punkt alle 30 m), Bild aus Sentinel-2, Wege, Wasser, Zeltplätze und Namen aus OpenStreetMap.
- Schwierigkeit auf den Routen aus der Recherche. Von 57 Routen sind 16 teilweise belegt und 41 geschätzt.

## Nachgeformt
- **15 Türme und Gipfel.** Torre Norte, Central und Sur, Fortaleza, die drei Cuernos, Máscara, Hoja, Espada, vier Gipfel des Paine Grande und Almirante Nieto. Den drei Torres fehlen in den freien Höhen 350 bis 700 m. Die Maße zwischen den bekannten Höhen sind geschätzt.
- **Loch am Paine Grande.** Nördlich vom Gipfel hat Copernicus eine glatt aufgefüllte Lücke. Dort und an der Scharte nördlich vom Torre Norte gelten die Höhen von ALOS (30 m, frei auch für Verkauf, die JAXA muss genannt werden und steht in der Karte).
- **Nordgipfel des Paine Grande.** OpenStreetMap setzt ihn auf einen Felsrücken mit rund 1.900 m. Er steht jetzt auf dem verschneiten Grat, den das Satellitenbild zeigt. Die Lage ist geschätzt.

## Anders als in der Massivliste
- **Torre Sur** stand 780 m zu weit im Norden, fast auf dem Torre Norte. Lage jetzt aus OpenStreetMap, südlich vom Torre Central. Seine Routen sind mit umgezogen.
- **Cuerno Principal** hat 2.110 statt 2.600 m. OpenStreetMap und der AAJ nennen rund 2.110 m, SummitPost rund 2.200 m, die gemessenen Höhen zeigen 2.003 m. Alle Höhen seiner Routen sind um 490 m gesenkt.
- **Paine Grande** liegt 600 m weiter nordöstlich, Höhe unverändert 2.884 m.
- Die Massivliste und die Recherche selbst sind nicht geändert. Jede Änderung steht mit Grund in `verfahren/konfig/massiv_15.json`.

## Berechnet oder geschätzt
- Die Linien fast aller Routen. Die Recherche nennt meist nur Höhe und Wand. An der Ostwand des Torre Central stehen elf Routen deshalb nebeneinander.
- **Cerro Fortaleza.** Der Weg von 1968 führt vom Ufer des Lago Nordenskjöld durch das Valle del Francés an die Südwestwand. In der Recherche lag das Seeufer mitten am Berg.
- **Versuche ohne überlieferten Grad.** Neun Versuche standen überall mit 3 in der Recherche. In steilen Wänden gilt jetzt ein passender Wert (4 bis 8), sonst gäbe es dort einen viel zu leichten Weg.
- Fünf Routen am Torre Central lagen auf denselben Feldern wie eine andere und verlaufen jetzt daneben.
- Schwierigkeit abseits der Routen aus Steilheit und Griffen. Fels überall fester Granit.
- Lawinen, Steinschlag, Eisschlag, Spalten und Wechten berechnet. Hauptwind aus Westen.

## Leichter als in echt
- Cerro Fortaleza (6 statt 7), Cuerno Principal (5 statt 6) und Almirante Nieto (3 statt 4), weil sich leichte Stücke verbinden lassen. Eine Sperre hätte echte Routen verändert.

## Was fehlt
- Die dunklen, brüchigen Kappen der Cuernos und des Fortaleza. Das Programm kennt an solchen Türmen nur eine Gesteinsart.
- Überhänge stehen als Angabe im Feld, ihre Form zeigt das Gelände nicht.
- Berghütten im Tal, weil ihr Baujahr nicht belegt ist. Eingetragen sind neun Zeltplätze (ohne Baujahr) und das Hotel Las Torres (1992).
- 18 Nebengipfel haben noch keinen Namen und heißen nach ihrer Höhe.
