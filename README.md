# Tastonettis – Album-Website

Statische Landingpage für das neue Album der Tastonettis (`index.html`, ab Veröffentlichung): Logo, Gruß, Albumcover, Streaming-Links und Impressum. Beim Laden liegt die ganze Seite unter einer Schneedecke: Man schiebt sie mit dem Finger (oder der Maus) frei; ab etwa der Hälfte rutscht der Rest ab. Oben rechts lässt sich der Schnee auch überspringen.

**Easter Egg:** Auf Handys und Tablets steht ganz unten „📱 Bitte schütteln“ – das Handy ist eine Schneekugel (`js/snowglobe.js`): Schütteln wirbelt Schnee auf, er sinkt immer dorthin, wo bei der aktuellen Haltung unten ist (auch kopfüber und quer), sammelt sich am Rand und schmilzt nach einer Weile. Auf dem iPhone fragt iOS nach dem ersten Wischen einmal nach der Erlaubnis für Bewegungsdaten. Die Sensordaten werden nur im Browser ausgewertet und nirgendwohin gesendet.

Zeigt das neue Album **„einundzwanzig“** (erscheint am 24.12.2026 um 14:10 Uhr, nur digital). Die Streaming-Links sind vorläufig Such-Links und werden durch die direkten Album-Links ersetzt, sobald sie vorliegen.

## Wartungsseite (bis zur Veröffentlichung des neuen Albums)

Der Ordner `wartung/` ist eine **eigenständige** Website, die bis zur Veröffentlichung die ganze Tastonettis-Website ersetzt:

- `index.html` – „Musik-Baustelle“ mit Countdown bis **24.12.2026, 14:10 Uhr** (neues Album, erscheint nur digital, Titel/Songs noch geheim; **kein** Weihnachtsalbum – nur der Erscheinungstag ist Heiligabend). Ist der Termin erreicht, erscheint „Das neue Album ist da!“.
- `impressum.html`, `datenschutz.html` – Rechtstexte (Grundlage: neue Tastonettis-Website, angepasst an diese Seite).
- `css/`, `js/`, `assets/` – alles, was die Seiten brauchen; nichts wird von außerhalb des Ordners geladen.

Hell/Dunkel folgt der Systemeinstellung und lässt sich oben rechts umschalten. Die Wahl wird ohne Cookies/Speicher als `?theme=…` an interne Links weitergegeben.

**Live schalten:** den *Inhalt* von `wartung/` in das Hauptverzeichnis des Webspaces von tastonettis.de hochladen (die bisherigen Dateien vorher sichern). Termin ändern: `data-release` in `wartung/index.html` und den Text des Countdown-Labels.

**Testen:** auf GitHub Pages unter `…/wartung/`.

## Design: hell & dunkel

Beide Seiten übernehmen Farben und Schriften der neuen Tastonettis-Website (Rot `#ed1c24`, Systemschrift, Überschriften in `ui-rounded`) und wechseln automatisch zwischen hellem und dunklem Design – je nach Systemeinstellung (`prefers-color-scheme`). Die Farben stehen als Variablen oben in `css/style.css` bzw. `css/wartung.css`.

## Lokal ansehen

```sh
python3 -m http.server 8000
# → http://localhost:8000
```

## Anpassen

| Was | Wo |
| --- | --- |
| Tastonettis-Logo | `assets/tastonettis-logo.svg` (von tastonettis.de) |
| Albumcover | Bild nach `assets/` legen und `src` von `.cover` in `index.html` anpassen (derzeit `assets/cover-einundzwanzig.jpg`). |
| CD-Titel / Interpret | `.title` und `.artist` in `index.html` |
| Streaming-Links | `href` der Einträge in `.services` (derzeit Such-Links nach „Tastonettis einundzwanzig“) |
| Impressum / Datenschutz | Links im `<footer>` (`https://tastonettis.de/impressum.php` und `/datenschutz.php`) |

## DSGVO

Die Seite lädt **nichts von fremden Servern**: Es werden die Systemschriften des Geräts genutzt (wie auf der neuen Tastonettis-Website), alle Bilder und Icons liegen unter `assets/`. Es gibt keine Cookies, kein Tracking und keine eingebetteten Player. Externe Dienste werden nur über normale Links erreicht, also erst, wenn man darauf klickt.

Die Regeln für künftige Änderungen stehen in `CLAUDE.md`. Prüfen lässt sich das mit:

```sh
python3 scripts/check-external.py
```

Die Prüfung läuft auch automatisch als GitHub Action bei jedem Push.

Markenlogos der Streamingdienste stammen aus [Simple Icons](https://simpleicons.org/) (CC0); das Amazon-Music-Logo ist der Original-Schriftzug aus Simple Icons 13 in Amazons Markenfarben auf einem abgerundeten Quadrat, das Qobuz-Logo ist das offizielle App-Icon von play.qobuz.com (lokal gespeichert).
