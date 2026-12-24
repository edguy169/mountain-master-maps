# Mountain Master, Karten

Die fertigen Karten des Spiels. Code, Recherche, Regeln und Bauprogramm liegen im Projekt `edguy169/mountain-master`.

Dieses Projekt wird als Ordner `massive/` in das andere geholt, dann stimmen alle Pfade:

    sh werkzeug/karten_holen.sh                      # alle Karten
    sh werkzeug/karten_holen.sh massiv_09_yosemite   # nur diese

- Je Karte ein Ordner, dazu `index.json` mit der Liste. Das Format steht in `FORMAT.md` im anderen Projekt.
- Hochgeladen wird eine Karte erst, wenn beide Prüfungen ja sagen. Keine Zwischenstände, denn jeder bleibt für immer im Projekt liegen.
- Keine Rohdaten, keine Schlüssel, keine Datei über 50 MB.
