# Installation in Firefox

Firefox verlangt für dauerhaft installierte Erweiterungen eine Signatur. Für den
Einstieg reicht die temporäre Installation — sie gilt bis zum Neustart.

## Temporär

1. `siedler-sammel-finder-<version>-firefox.zip` aus den
   [Releases](https://github.com/smartonaut/siedler-sammel-finder/releases) entpacken.
2. `about:debugging#/runtime/this-firefox` öffnen.
3. **Temporäre Erweiterung laden …** anklicken.
4. Im Ordner die Datei `manifest.json` auswählen.
5. Spiel neu laden.

Nach einem Firefox-Neustart ist die Erweiterung weg und muss erneut geladen werden.

## Dauerhaft

* Signierte Fassung über addons.mozilla.org installieren, sobald veröffentlicht.
* Oder **Firefox Developer Edition / Nightly** und in `about:config`
  `xpinstall.signatures.required` auf `false` setzen; dann lässt sich das Paket
  dauerhaft installieren.

## Typische Stolperstelle

Läuft Firefox als **Snap**, kann es nur Profile unterhalb des Home-Verzeichnisses
lesen. Für eigene Tests mit `web-ext` deshalb ein Profil unter `$HOME` verwenden —
ein Profil unter `/tmp` führt zu `connect ECONNREFUSED`, obwohl Firefox startet.

