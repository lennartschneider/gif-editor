# GIF Editor

Wandelt ein Video in ein GIF um – direkt im Browser, ohne Installation, ohne Konto, ohne Upload. **Dein Video verlässt deinen Rechner nicht.**

**Online nutzen:** [lennartschneider.github.io/gif-editor](https://lennartschneider.github.io/gif-editor/)

## Was er kann

- Video per Drag & Drop oder Dateiauswahl laden (am besten MP4/H.264 oder WebM)
- Abspielen mit Zeitleiste; mehrere Abschnitte, die hintereinander zu einem GIF zusammengeschnitten werden
- Doppelklick auf eine freie Stelle der Zeitleiste = neuer Abschnitt, Doppelklick auf einen Abschnitt = löschen, Strg+Z / Strg+Y = rückgängig / wiederholen
- Start/Ende per Zeitleiste, Zahlenfeld oder „Aktuelle Position“
- Breite, Bilder/s, Farben, Dithering, Wiederholung und Tempo einstellbar; Dateigröße wird vorab geschätzt
- GIF-Vorschau im Editor, Speichern als Download

## Technik

Reine Webseite (HTML/JS), GIFs werden mit [gifenc](https://github.com/mattdesl/gifenc) (MIT) im Browser erzeugt. Die Bilder werden per `<video>` und Canvas aus dem Video geholt; welche Videoformate laufen, hängt daher vom Browser ab.

Lokal starten: Ordner in einem beliebigen Webserver öffnen, z. B. `python -m http.server` und <http://localhost:8000>.

Beispielvideo (`beispiel/`): „Drone Footage of People Climbing Ice Formation“ von Thomas Tapp, [CC0](https://creativecommons.org/publicdomain/zero/1.0/) – [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Drone_Footage_of_People_Climbing_Ice_Formation.webm); verkleinert, ohne Ton.

Lizenz: MIT
