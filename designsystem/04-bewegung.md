# 04 Bewegung

Quelle: `main.js` (eigene Feder-Engine, kein externer Code; Konstanten in `quellen/main_bewegungskonstanten.js`).

## Grundsatz
- Alles federt weich und kritisch gedaempft ein, nichts springt oder dreht sich wild.
- Federn statt Kurven: `{ tension, friction }` (Stil react-spring). Ein gemeinsamer Ticker treibt alle.
- CSS-Uebergaenge fuer Kleines: `--duration-fast 150ms`, `--duration-normal 250ms`, `--ease-entrance cubic-bezier(.2,0,0,1)`.
- `prefers-reduced-motion`: alles steht, Titel statisch, Fotos sofort sichtbar, Aktuell-Knopf ohne Animation.

## Muster
| Muster | Wo | Werte |
|---|---|---|
| Woerter nacheinander von unten | Titel, Texte | Titel Feder HEAD 180/26, Abstand 55 ms; Text COPY 210/28, 22 ms |
| Foto oeffnet sich von oben (Maske) | Karten, Team | MASK 70/24, Karten nacheinander 180 ms |
| Parallaxe / Drift | Hero, Karten, Kontakt | PARALLAX 120/26, Karten-Drift 90/55/55/90 px |
| Bodenwechsel hell/dunkel | ganze Seite | GROUND 22.5/13 (ab 768), mobil scroll-gekoppelt 170/26, Testlinie 50 % (mobil 65 %) |
| Zahl zaehlt hoch | Kennzahlen, Ladepanel | COUNT 90/34, Laden FILL 15/15 |
| Hover-Roll | Knoepfe, Labels | ROLL 260/26, Pfeiltausch SWAP 300/26, Punkte CORNER 300/22 |
| Knopf-Fuellung | .dbtn | Signal Green von unten (scaleY), LINK_FILL 240/30 |
| Bildwechsel | Unternehmen, Prozess | ruhiges Ueberblenden «Clear» (Vorschau Uebergaenge 04, Kundenentscheid 20.11.) |
| Prozess | Schritte | Auto-Weiterschalten 3800 ms, Buehne kippt max 12 Grad, Tiefe 18 |
| Tafel ueber Karte | Kompetenzen | PANEL 140/24 auf clip-path |
| Zeilen | Team | ROW_REVEAL 55/22, Abstand 220 ms |
| Header ausblenden | Handy quer | ab 6 px Scrollweg |
| Aktuell-Knopf «Glanz» | Hero | Lichtstreif Fresh Mint 50 %, alle 5 s |

## Fuer Folien und andere Medien (sinngemaess)
PowerPoint: «Wischen von unten» oder «Erscheinen», rund 0.3 s, keine Spruenge oder Drehungen.
Video (Blender, Skill iro-produktvideo): gleiche Haltung, weich einfedern, ruhige Kamera.
