# Veröffentlichung in den Stores

Die Pakete entstehen mit `python3 build.py`:

| Paket | Ziel-Store |
|---|---|
| `dist/siedler-sammel-finder-<v>-chromium.zip` | Chrome Web Store, Microsoft Edge Add-ons, Opera Add-ons |
| `dist/siedler-sammel-finder-<v>-firefox.zip` | addons.mozilla.org (AMO) |

Opera, Edge, Brave und Vivaldi nehmen dasselbe ZIP wie Chrome — dieselbe
Manifest-V3-Fassung. Opera GX nutzt dieselbe Technik.

## Was jeder Store braucht

* Entwicklerkonto (Chrome: einmalige Gebühr, Edge/Opera/AMO kostenlos)
* ZIP mit `manifest.json` im Wurzelverzeichnis
* Kurz- und Langbeschreibung sowie mindestens ein Screenshot
* Datenschutzerklärung als URL:
  <https://smartonaut.github.io/siedler-sammel-finder/datenschutz.html>
* Begründung der Berechtigungen (siehe unten)

## Begründung der Berechtigungen

| Berechtigung | Begründungstext |
|---|---|
| `declarativeNetRequest` | Biegt ausschließlich Bild-Anfragen bestimmter Spiel-Assets auf ein eigenes Markerbild um. Kein Zugriff auf Seiteninhalte, keine Ausführung von Fremdcode. |
| `storage` | Merkt sich den Ein-/Aus-Schalter des Markers. |
| Host `https://www.diesiedleronline.de/*` | Regeln sollen nur im Spiel greifen. |

## Stand

* Chromium-Paket: in Brave (Chromium 158) und **Opera 143 (Chromium 160)** per
  Ende-zu-Ende-Test belegt.
* Firefox-Paket: `web-ext lint` ohne Fehler, temporär installierbar.
* Store-Einreichung noch offen — dafür sind Konten und manuelle Freigabe nötig.
