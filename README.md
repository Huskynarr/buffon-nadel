# Buffonsches Nadelproblem – Mathematik interaktiv

Wirf Nadeln einzeln oder massenhaft und sieh zu, wie die π-Schätzung im Konvergenzgraphen mit 95-%-Band auf π zuläuft.

*Buffon's needle problem* – Throw needles one at a time or by the thousand and watch the π estimate converge inside a 95% confidence band.

Lernspiel der Abteilung **Mathematische Stochastik** für die Spiele-Seite des Mathematischen Instituts
(Universität Freiburg), eingebettet unter `https://gloredhel.mathematik.privat/spiele/#buffon-nadel`.

## Screenshot
![Vorschau](screenshot.png)

## Funktionen
- Einzelwurf, Serien und Dauerregen
- Wette: Wie viele Nadeln für 2 Nachkommastellen?
- Nadellänge und Linienabstand einstellbar
- Deutsch und Englisch (`?lang=de|en`, sonst Browsersprache), Dark Mode, reduzierte Bewegung
- Abschnitt „Die Mathematik dahinter“ direkt im Spiel

## Mathematische Konzepte
- Geometrische Wahrscheinlichkeit, P = 2ℓ/(πd)
- Monte-Carlo-Schätzung, Gesetz der großen Zahlen
- Konfidenzintervalle, Konvergenzrate 1/√n

## Projektstruktur

- `index.html`: komplette Anwendung (HTML, CSS, JavaScript in einer Datei, keine externen Ressourcen).
- `show.py`: Python-GTK3/WebKit2-Wrapper für die Vollbildanzeige (X, ESC oder Q schließt).
- `start-buffon-nadel`: Startskript für den Galadriel-Kiosk.
- `screenshot.png`: Vorschaukachel für die Spiele-Übersicht (960×600, `index.html?demo=1`).

## Starten der Anwendung

### Standalone (lokaler Browser)
`index.html` in einem modernen Webbrowser öffnen. `?demo=1` zeigt einen festen Demo-Zustand.

### Standalone (Vollbild-Fenster)
```bash
python3 show.py
```
Benötigt `python3-gi` und `gir1.2-webkit2-4.1` (Ubuntu 24.04).

### Spiele-Seite
Das Bau-Skript `tools/spiele-bauen.sh` im Repo `math-it/mathematik-startseite` übernimmt
`index.html` und `screenshot.png` in das Spiele-Paket.

## Repository und Spiegel

- Hauptrepo: `git@elrond.mathematik.privat:math-it/buffon-nadel.git` (gitlab.mathematik.privat) – hier entwickeln.
- Spiegel (automatisch, nur lesen): https://gitlab.uni-freiburg.de/math-it/buffon-nadel und
  https://github.com/Huskynarr/buffon-nadel

## Lizenz
MIT, siehe [LICENSE](LICENSE).
