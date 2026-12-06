# Storm Falcon

Trägerflieger über den Koralleninseln – ein 3D-Arcade-Flugspiel im Browser.

**▶ [Jetzt spielen](https://r-winkler.github.io/storm-falcon/)**

## Das Spiel

Du startest vom Flugzeugträger, zerstörst die rot markierten Pflichtziele auf den Inseln und landest anschliessend wieder sauber auf dem Deck. Dort wird automatisch aufgetankt, repariert und nachgeladen.

Fünf Missionen werden nacheinander freigeschaltet:

1. Erstflug
2. Flakriegel
3. Nachschublinie
4. Luftalarm
5. Eisenfestung

Unterwegs warten Flak, Bunker, Radartürme, Versorgungsboote und Abfangjäger. Sprit, Bomben und Raketen sind begrenzt – wer zu lange draussen bleibt, muss im Gleitflug zurück zum Träger.

## Auf dem Handy installieren

Das Spiel ist eine installierbare Web-App (PWA). Dazu den Spiel-Link im Browser öffnen und:

- **Android (Chrome):** Menü ⋮ → «App installieren» bzw. «Zum Startbildschirm hinzufügen»
- **iPhone/iPad (Safari):** Teilen-Symbol → «Zum Home-Bildschirm»

Danach startet Storm Falcon im Vollbild und läuft nach dem ersten Laden auch offline.

## Steuerung

| Taste | Aktion |
| --- | --- |
| `→` / `←` (auch `D` / `A`) | mehr / weniger Gas |
| `↑` / `↓` (auch `W` / `S`) | Nase hoch / runter – Durchziehen ergibt eine Kehrtwende |
| `Leertaste` | Maschinengewehr |
| `B` (auch `X`) | Bombe abwerfen |
| `R` (auch `C`) | Rakete |
| `P` (auch `Esc`) | Pause |
| `M` | Ton an/aus |

Auf Touch-Geräten gibt es Bildschirmtasten.

**Landen:** von rechts anfliegen, Gas wegnehmen, flach und langsam aufsetzen.

## Technik

Das ganze Spiel steckt in einer einzigen Datei, `index.html`. Gerendert wird mit [three.js](https://threejs.org/), das von einem CDN geladen wird. `manifest.webmanifest`, `sw.js` und `icons/` machen daraus eine installierbare Web-App; der Service Worker speichert Spiel und three.js für den Offline-Betrieb. Die Sprache (Deutsch/Englisch) richtet sich nach dem Browser; Fortschritt und Bestwerte werden lokal im Browser gespeichert.

Lokal spielen: `index.html` im Browser öffnen.
