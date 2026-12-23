# Selbst bauen und die Liste pflegen

Voraussetzungen: Python 3 mit Pillow, ein Chromium-Browser für den Test, optional
Node.js für `web-ext`.

## Bauen

```bash
python3 mk_marker.py --preview   # Marker und Icons zeichnen
python3 build.py                 # ext/ + dist/{chromium,firefox} + ZIPs
```

`build.py` liest `collectibles.txt`, erzeugt `rules.json` und schreibt je eine
Manifest-Fassung für Chromium (Service Worker) und Firefox (Event-Page).

## Testen

```bash
brave-browser --headless=new --user-data-dir=/tmp/ext-test \
  --remote-debugging-port=9289 --load-extension=$PWD/dist/chromium about:blank

python3 test_ext.py 9289
```

Erwartet: gelisteter Sprite → Bytezahl von `marker.png`, nicht gelisteter Sprite →
unverändert. Ausgabe `ERGEBNIS: BESTANDEN`.

Firefox-Manifest prüfen:

```bash
npx web-ext lint --source-dir dist/firefox
```

## Liste nach einem Spiel-Update pflegen

1. Spiel laden und Anfragen mitschneiden:

   ```bash
   python3 capture_diff.py 9233 80
   ```

   Das Skript lädt die Seite neu, sammelt
   `/frontend/GFX_HASHED/building_lib/<sha1>.png` und legt unbekannte Sprites in
   `candidates_diff/` ab.

2. Kandidaten ansehen und im Spiel gegenprüfen — ein Marker auf einem Gebäudeteil ist
   ein Fehltreffer.

3. Bestätigte Kennungen in `collectibles.txt` eintragen, `python3 build.py` bauen,
   Version anheben, Release veröffentlichen.

## Warum es keine Namensliste gibt

Der Client lädt Sprites inhaltsadressiert; es gibt keine öffentliche Tabelle von
Typname zu Bildkennung. Neue Sammelobjekte lassen sich nur über den Mitschnitt der
Anfragen und eine Sichtprüfung finden.

