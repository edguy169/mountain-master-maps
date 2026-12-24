# Fitz Roy und Cerro Torre (Nr. 10), was geschätzt ist und was fehlt

Stand 24.12.2026. Gebaut mit `verfahren/landschaft/patagonien/`. 114.735 Felder, alle 343 Einträge der Recherche sind drin (310 Routen mit eigener Linie, 33 Verweise auf eine Route).

## Stand der Prüfungen
- `pruefen.py 10` meldet `FERTIG: ja`, `widerspruch.py 10` meldet `WIDERSPRUCHSFREI: ja`, Selbsttest 37 von 37.
- Hinweise, keine Fehler. 9 Felder, deren Nachbarn alle viel leichter oder schwerer sind, 365 seltene Kombinationen, 13 Routen gehen unterwegs 150 bis 240 m bergab.

## Gemessen oder belegt
- Gelände abseits der Türme aus Copernicus (ein Punkt alle 30 m), Bild aus Sentinel-2, Wege, Wasser und Namen aus OpenStreetMap.
- Höhe und Lage aller 17 Zielgipfel aus der Massivliste.
- Schwierigkeit, Griffe, Haken und Eis auf den Routen aus der Recherche. Von 310 Routen sind 21 belegt, 113 teilweise, 176 geschätzt.

## Nachgeformt
- **21 Türme.** Die freien Höhen zeigen sie als runde Hügel, am Cerro Torre fehlen rund 580 m, am Fitz Roy rund 550 m. Jeder Turm hat jetzt seine echte Höhe und je Himmelsrichtung einen eigenen Querschnitt aus Höhe, Wandhöhe und Beschreibung der Recherche. Die Maße dazwischen sind geschätzt.
- **Kleine Formen** (Pfeiler, Rinnen, Absätze an den Türmen) sind ein festes Muster und nicht vermessen.
- **Waagrechte Absätze am Fuß der Türme** und an den Scharten sehen in der Ansicht stellenweise aus wie eine Hutkrempe. Sie sind breiter und glatter als in echt.
- **Überhänge und die Eispilze** stehen als Angabe im Feld, ihre Form zeigt das Gelände nicht.

## Berechnet oder geschätzt
- Schwierigkeit abseits der Routen aus Steilheit und Griffen. Griffe und Haken dort aus einem festen Muster für Granit.
- Die Linien fast aller Routen. Die Recherche nennt oft nur die Höhe der Punkte, nicht die Lage. Solche Routen stehen im Modell nebeneinander.
- Eis an den Türmen nur auf flachen Absätzen, auf den Gipfelpilzen und an der Westseite des Cerro Torre. Das Gletscherarchiv zählt ganze Türme zum Eis, das ist nicht übernommen.
- Lawinen, Steinschlag, Eisschlag, Spalten und Wechten berechnet. Wo die Recherche eine Gefahr nennt, gilt mindestens Stufe 2. Hauptwind aus Westen.

## Leichter als in echt
- **Aguja Mermoz.** Der leichteste Weg im Modell hat 5, die leichteste echte Route 7.
- **Cerro Piergiorgio.** 6 statt 7.
- **Aguja Guillaumet.** 4 statt 5.
- Grund ist jedes Mal, dass sich leichte Stücke verschiedener Routen zu einem Weg verbinden lassen. Eine Sperre hätte echte Routen verändert.

## Berichtigte Punkte
- Brecha de los Italianos, La Silla, Paso Superior und Piedra Negra stehen jetzt auf der Lage aus OpenStreetMap.
- Polacos (1.390 statt 1.600 m) und Laguna Torre (634 statt 700 m) haben die Höhe des Geländes.
- Acht Punkte in der Südwand des Cerro Torre lagen mehrere hundert Meter vor der Wand. Sie stehen jetzt auf ihrer Höhe in der Wand.
- Kopf und Sattel des Goretta-Pfeilers lagen auf der Aguja Val de Biois, jetzt näher am Fitz Roy.
- Pilar Oeste Chico (Cerro Pollone) und MacLeod-Muskett (Guillaumet) haben eine eigene Linie, weil sie sonst auf anderen Routen lagen.
- Der übliche Abstieg vom Fitz Roy führt an der 300 m hohen Eisflanke als Firnhang hinab, nicht als Abseilstelle.
- Die Recherche selbst ist unverändert. Alle Änderungen stehen mit Grund in `verfahren/konfig/massiv_10.json`.

## Versetzte Routen
46 Routen lagen auf denselben Feldern wie eine andere oder hatten für ihre schwerste Stelle keinen Platz. Sie verlaufen jetzt daneben.
- **Aguja Guillaumet** (17). Anker-Piola (Ostwand), ¡Aupa 40! (Ostwand), Beger-Jennings (Ostwand), Condori-Korten (Variante der Beger-Jennings), Couloir Fowler (Ostwand), Courrier du Sud (Variante der Beger-Jennings), Hard Saying' not Knowing (Ostwand), Klettertren (Variante der Beger-Jennings), Padrijo (Westwand), Rayo de Luz (Westwand), Rosasco-Cuiñas (Variante am Nordwestgrat), So Long Charlie (Variante des Couloir Fowler), Tee Pitelka (Westwand), Terre des Hommes (Variante der Beger-Jennings), The Gambler (Ostwand), Von Bürgermeister (Westwand), Wake Up! (Ostwand)
- **Aguja Standhardt** (6). Ostwand Chaverri und Plaza (Versuch 1993), El Caracol (Ost- und Südwand), Extreme Emotions (Ostwand), Motivaciones Mixtas (Ostpfeiler und Exocet), Tomahawk (Ostwand), Torre Traverse, Stück an der Aguja Standhardt (Aufstieg über die Exocet)
- **Fitz Roy** (6). Asado (Südwand links der Canadian Route), Anglo-Americana (Südsüdost-Sporn), Californian Roulette (Dean Potters Alleingang 2002 auf der Californiana-Linie), Franco-Argentina (Verbindung ab der Francesa), The Canadian Route (Südwand), The Colorado Route (Südwand)
- **Aguja Poincenot** (4). Beggars Banquet (Ostwand, Versuch 2020), Bransby-Tresch (Südwestwand, 2004), Fühle dich stark, aber nicht unsterblich (Ostwand), Travesía Copp-Wharton, Stück am Poincenot (Fonrouge-Rosasco)
- **Aguja Saint Exupery** (4). Italiana (Ostpfeiler), Kozulj-Magaldi (Variante der Italiana), Mir (Südwand), Petit Prince, direkte Variante Driel-Fine
- **Aguja Rafael Juarez** (3). Chilensis (Variante des Filo Oeste), Davis-Robbins oder Schaffer (Variante des Filo Oeste), Los Millenials (Variante des Filo Oeste)
- **Cerro Torre** (2). Reverse Torre Traverse (Travesía del Oso Buda), Stück am Cerro Torre über die Ragni, Filo Sureste (Südostgrat, faire Mittel)
- **Cerro Pollone** (1). Carstens Traverse (Gran Gendarme zum Cerro Pollone, unvollendet)
- **El Mocho** (1). Moribito (Variante der Grey Yellow Arrow)
- **Punta Herron** (1). Travesía del Torre, Teil an der Punta Herron
- **Torre Egger** (1). Torre Traverse, Stück am Torre Egger (Huber-Schnarf ab dem Col de la Luz)

## Was fehlt
- Die Westseite über dem Inlandeis hat kein Tal als Grenze, dort läuft der Rand über flaches Eis.
- Höhe des Torre Egger ist strittig (2.685 m in der Liste, 2.850 m in OpenStreetMap). Im Modell ist er deshalb niedriger als die Punta Herron.
