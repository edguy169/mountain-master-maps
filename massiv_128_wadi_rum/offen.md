# Wadi Rum (Nr. 128, Stück 162.1), was geschätzt ist und was fehlt

Stand 24.12.2026, Version 2 (Sand als eigener Boden), erste Karte einer Wüste. 34.603 Felder, davon 18.444 in 381 Wandnetzen, 24 Routen und ein Verweis (leichtester Weg), 93 km².

## Stand der Prüfungen
- `pruefen.py 128` meldet `FERTIG: ja`, `widerspruch.py 128` meldet `WIDERSPRUCHSFREI: ja`, Selbsttest 36 von 36.
- Hinweise (keine Fehler): Felder, deren Nachbarn alle mindestens 4 Punkte leichter oder schwerer sind, meist glatte Sperren, und seltene Kombinationen. Stichprobe von 40 Feldern gelesen.

## Gemessen
- Fuß, Oberkante und Gipfelhöhen aus Copernicus (30 m). Feinere freie Höhendaten für Jordanien wurden nicht gefunden.
- Satellitenbild (Sentinel-2), Wege und Namen aus OpenStreetMap.

## Geschätzt
- **Steilheit und Form der Wände.** In den 30-m-Daten ist die Ostwand des Jebel Rum ein Hang von rund 60 Grad. Der steile Teil ist zu einer Wand von im Mittel rund 80 Grad zusammengezogen. Pfeiler und Nischen von einigen Metern sind geschätzt. Schluchten unter rund 30 m Breite fehlen oder sind zu flach.
- **Wo ein leichter Weg belegt ist, bleibt der Hang wie gemessen** (Sheikh Hamdan, Thamudic Way, Grat von Rijm Assaf, Sporn des Abstiegs).
- **Lage aller Routen.** Schon in der Recherche geschätzt. Die 14 langen Linien der Ostwand standen dort rund 10 m nebeneinander. Reihenfolge von Süd nach Nord bleibt, der Abstand ist jetzt rund 33 m. Towering Inferno beginnt wie in echt auf Inferno.
- **Höhen der Routen.** Wegpunkte und Abschnitte sind auf das Gelände gesetzt und im selben Verhältnis gestreckt. Die alten Werte stehen in der Recherche unter `wegpunkte_recherche` und `abschnitte_recherche`. Die Ostwand ist im Modell dort, wo die Routen laufen, 300 bis 420 m hoch, die Recherche nennt bis 445 m.
- **Schwere kurze Stellen auf flachem Fels.** Die Bohrhakenquerung und der Riss oben auf Hammad's Way liegen im Modell auf 12 bis 17 Grad. Stufen von wenigen Metern zeigen die Höhendaten nicht. Der Wert der Stelle stimmt, die Steilheit des Felds nicht.
- **Abstieg.** Von sieben Abseilstellen zeigt das Modell die beiden untersten (zusammengefasst, 65 m). Bei den oberen fünf (5 bis 45 m) geht man im Modell über Platten.
- **Gestein.** Überall Sandstein, Festigkeit normal, wie in der Recherche. Der dunkle Sockel ist in echt zum Teil Granit.
- **Sand.** Lose Sandflächen und Dünen haben den Boden Sand (2.030 Felder, 23,5 km²), erkannt an der roten Farbe im Satellitenbild und der Neigung. Die Grenze zu festem Wüstenboden ist geschätzt. Fester Boden aus Kies und Schutt am Wandfuß bleiben Geröll.

## Fällt auf
- **Ostwand.** Ihr Vergleichswert ist 5, obwohl jede ganze Route dort mindestens 7 hat. Wer zwischen benachbarten Routen quert, findet einen Weg mit höchstens 5, der nur über Felder echter Routen läuft, und die darf das Verfahren nicht versperren. Ebenso an der Südostwand (4).
- **Jebel Um Ishrin.** Im Höhenmodell 1.689 m, OpenStreetMap nennt 1.733 m. Das Modell gilt, die andere Zahl steht als `hoehe_karte` dabei.
- **Jebel Rum.** 1.737 m im Modell, 1.754 m in der Recherche (erlaubt sind 30 m Abweichung).

## Fehlt
- Kurze und mittlere Routen am Nordplateau und an den Nachbarbergen (Jebel Um Ishrin, Nassrani, Kharaza), nicht recherchiert.
