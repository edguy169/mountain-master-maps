# Fitz Roy und Cerro Torre (Nr. 10), was geschätzt ist und was fehlt

Stand 24.12.2026, Version 3 mit berichtigten Absätzen an den Türmen und Bergseiten. Gebaut mit `verfahren/landschaft/patagonien/`. 114.579 Felder, alle 343 Einträge der Recherche sind drin (310 Routen mit eigener Linie, 33 Verweise auf eine Route).

## Stand der Prüfungen
- `pruefen.py 10` meldet `FERTIG: ja`, `widerspruch.py 10` meldet `WIDERSPRUCHSFREI: ja`, Selbsttest 37 von 37.
- Hinweise, keine Fehler. 9 Felder, deren Nachbarn alle viel leichter oder schwerer sind, 374 seltene Kombinationen, 7 Routen gehen unterwegs 160 bis 210 m bergab.

## Gemessen oder belegt
- Gelände abseits der Türme aus Copernicus (ein Punkt alle 30 m), Bild aus Sentinel-2, Wege, Wasser und Namen aus OpenStreetMap.
- Höhe und Lage aller 17 Zielgipfel aus der Massivliste.
- Schwierigkeit, Griffe, Haken und Eis auf den Routen aus der Recherche. Von 310 Routen sind 21 belegt, 113 teilweise, 176 geschätzt.

## Nachgeformt
- **21 Türme.** Die freien Höhen zeigen sie als runde Hügel, am Cerro Torre fehlen rund 580 m, am Fitz Roy rund 550 m. Jeder Turm hat jetzt seine echte Höhe und je Himmelsrichtung einen eigenen Querschnitt aus Höhe, Wandhöhe und Beschreibung der Recherche. Die Maße dazwischen sind geschätzt.
- **Kleine Formen** (Pfeiler, Rinnen, Absätze an den Türmen) sind ein festes Muster und nicht vermessen.
- **Absätze und Scharten** sind schräg und unregelmäßig. Schnee liegt dort nur bis rund 45 Grad in Mulden und bis rund 30 Grad auf Rücken. Die genaue Form ist geschätzt.
- **Überhänge und die Eispilze** stehen als Angabe im Feld, ihre Form zeigt das Gelände nicht.

## Berechnet oder geschätzt
- Schwierigkeit abseits der Routen aus Steilheit und Griffen. Griffe und Haken dort aus einem festen Muster für Granit.
- Die Linien fast aller Routen. Die Recherche nennt oft nur die Höhe der Punkte, nicht die Lage. Solche Routen stehen im Modell nebeneinander.
- Eis an den Türmen nur auf flachen Absätzen, auf den Gipfelpilzen und an der Westseite des Cerro Torre. Das Gletscherarchiv zählt ganze Türme zum Eis, das ist nicht übernommen.
- Lawinen, Steinschlag, Eisschlag, Spalten und Wechten berechnet. Wo die Recherche eine Gefahr nennt, gilt mindestens Stufe 2. Hauptwind aus Westen.

## Leichter als in echt
- **Aguja Mermoz.** Der leichteste Weg im Modell hat 5, die leichteste echte Route 7.
- **Cerro Piergiorgio.** 6 statt 7.
- Grund ist beide Male, dass sich leichte Stücke verschiedener Routen zu einem Weg verbinden lassen. Eine Sperre hätte echte Routen verändert.

## Berichtigte Punkte
- Brecha de los Italianos, La Silla, Paso Superior und Piedra Negra stehen jetzt auf der Lage aus OpenStreetMap.
- Polacos (1.390 statt 1.600 m) und Laguna Torre (634 statt 700 m) haben die Höhe des Geländes.
- Acht Punkte in der Südwand des Cerro Torre lagen mehrere hundert Meter vor der Wand. Sie stehen jetzt auf ihrer Höhe in der Wand.
- Kopf und Sattel des Goretta-Pfeilers lagen auf der Aguja Val de Biois, jetzt näher am Fitz Roy.
- Pilar Oeste Chico (Cerro Pollone), MacLeod-Muskett (Guillaumet) und Italiana (Saint-Exupéry) haben eine eigene Linie, weil sie sonst auf anderen Routen lagen.
- Der übliche Abstieg vom Fitz Roy führt an der 300 m hohen Eisflanke als Firnhang hinab, nicht als Abseilstelle.
- Die Recherche selbst ist unverändert. Alle Änderungen stehen mit Grund in `verfahren/konfig/massiv_10.json`.

## Versetzte Routen
50 Routen lagen auf denselben Feldern wie eine andere oder hatten für ihre schwerste Stelle keinen Platz. Sie verlaufen jetzt daneben.
- **Aguja Guillaumet** (18). Anker-Piola (Ostwand), ¡Aupa 40! (Ostwand), Beger-Jennings (Ostwand), Condori-Korten (Variante der Beger-Jennings), Couloir Fowler (Ostwand), Courrier du Sud (Variante der Beger-Jennings), Klettertren (Variante der Beger-Jennings), MacLeod-Muskett (Ostwand), Padrijo (Westwand), Pilar del Quinto Sol (Ostwand), Rayo de Luz (Westwand), Richard-Simmons (Variante, Ostwand), Rosasco-Cuiñas (Variante am Nordwestgrat), So Long Charlie (Variante des Couloir Fowler), Tee Pitelka (Westwand), Terre des Hommes (Variante der Beger-Jennings), The Gambler (Ostwand), Von Bürgermeister (Westwand)
- **Fitz Roy** (7). Asado (Südwand links der Canadian Route), Boris Simoncic (Südwand), Anglo-Americana (Südsüdost-Sporn), Californian Roulette (Dean Potters Alleingang 2002 auf der Californiana-Linie), Francesa (Südflanke, französische Route), Franco-Argentina (Verbindung ab der Francesa), The Canadian Route (Südwand)
- **Aguja Standhardt** (5). Ostwand Chaverri und Plaza (Versuch 1993), Extreme Emotions (Ostwand), Motivaciones Mixtas (Ostpfeiler und Exocet), Tomahawk (Ostwand), Torre Traverse, Stück an der Aguja Standhardt (Aufstieg über die Exocet)
- **Aguja Poincenot** (4). Beggars Banquet (Ostwand, Versuch 2020), Bransby-Tresch (Südwestwand, 2004), Fühle dich stark, aber nicht unsterblich (Ostwand), Travesía Copp-Wharton, Stück am Poincenot (Fonrouge-Rosasco)
- **Aguja Saint Exupery** (4). Kozulj-Magaldi (Variante der Italiana), Last Gringo Standing (Südwestwand), Mir (Südwand), Petit Prince, direkte Variante Driel-Fine
- **Aguja Rafael Juarez** (3). Chilensis (Variante des Filo Oeste), Davis-Robbins oder Schaffer (Variante des Filo Oeste), Los Millenials (Variante des Filo Oeste)
- **Cerro Pollone** (2). Maracaibo (Westpfeiler), Cara Sur (Südwand, erste Besteigung)
- **Cerro Torre** (2). Reverse Torre Traverse (Travesía del Oso Buda), Stück am Cerro Torre über die Ragni, Filo Sureste (Südostgrat, faire Mittel)
- **Aguja De L S** (1). The Gentlemen's Club (Südwand)
- **Cerro Piergiorgio** (1). Gringos Locos (Nordwestwand)
- **El Mocho** (1). Moribito (Variante der Grey Yellow Arrow)
- **Punta Herron** (1). Travesía del Torre, Teil an der Punta Herron
- **Torre Egger** (1). Torre Traverse, Stück am Torre Egger (Huber-Schnarf ab dem Col de la Luz)

## Bergseiten berichtigt
- Zehn Routen lagen auf der falschen Seite ihres Turms und stehen jetzt in der Wand, die ihr Name nennt. Aguja Standhardt (Otra Vez, Festerville, Nordwand-Versuche 1998, El Caracol, Hall und Whittle 1977), Aguja Saint-Exupéry (Condorito, Versuch Galgo und Gratton), Aguja Desmochada (El Cóndor, Puerta Blanca), Aguja de l'S (The Art of War).
- Fünf meldet die Prüfung noch, vier davon passen. Cumbre Sur und Cristalli nel Vento, der Versuch von 1968 und die Linien am El Mocho enden vor dem Gipfel, deshalb misst die Prüfung den Zustieg.
- Travesía Cresta Sur (Guillaumet) endet im Modell am Gipfel. Das Stück vom Gipfel zur Scharte nach Süden fehlt.

## Was fehlt
- Die Westseite über dem Inlandeis hat kein Tal als Grenze, dort läuft der Rand über flaches Eis.
- Höhe des Torre Egger ist strittig (2.685 m in der Liste, 2.850 m in OpenStreetMap). Im Modell ist er deshalb niedriger als die Punta Herron.
