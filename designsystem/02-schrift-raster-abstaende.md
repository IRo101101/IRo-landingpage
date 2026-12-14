# 02 Schrift, Raster, Abstaende, Breakpoints

## Schrift
- Einzige Schrift: **Inter** (variabel 100 bis 900, SIL Open Font License). Web: `assets/fonts/inter.woff2`
  (selbst gehostet). Office: `assets/fonts/Inter-Regular.ttf`, `Inter-Medium.ttf`, `Inter-Bold.ttf`.
- Schnitte im Einsatz: Regular 400 (Text, Labels), Medium 500 (Titel, Namen, Zahlen, Links im Fliesstext).
- **Keine Versalien** seit 18.10.2026 (vorher 26 Regeln `uppercase`). Abkuerzungen bleiben gross (AG, FEM, CFD, EFZ, DE/EN).
- Keine Unterstreichungen, nirgends. Links tragen Gewicht (500) und Farbe beim Hover.

| Rolle | Gewicht | Zeilenabstand | Laufweite |
|---|---|---|---|
| Display / Titel (h1 bis h3, Schritte) | 500 | 0.95 (`--leading-display`) | -0.02em |
| Namen in Zeilen | 500 | 1.05 | -0.02em |
| Labels, Navigation, Knopf, Kicker | 400 | 1.2 | -0.01em (`--tracking-nav`) |
| Fliesstext Startseite | 400 | 1.2 bis 1.25 | 0 |
| Fliesstext Unterseiten | 400 | 1.5 | 0 |

## Schriftgroessen (rem, 1 rem = 16 px auf 1440 px Breite)

| Element | Handy <768 | Tablet 768 | 1024 | 1440 |
|---|---|---|---|---|
| Hero-Titel h1 | 2.5 | 3 | 3 | 4.5 (72 px) |
| Hero-Schlusszeile | 2.125 | 2.25 | 2.75 | 4.5 |
| Sektionstitel (`--section-title`) | 2 bis 2.25 | 2.5 | 2.75 | 3.4375 (55 px) |
| Unternehmen-Titel | 2 | 2.75 | 2.5 | 2.875 |
| Prozess-Schritt | 2.75 | 4.5 | 5.875 | 5.875 |
| Unterseite h1 | min(2.25, 8.5vw) | 3 | 3 | 3.4375 |
| Unterseite h2 / h3 | 1.5 / 1.25 | | | |
| Zeilen-Name | 1.5 | | | |
| Karten-Titel | 1.25 | | | |
| Lead | 1.25 | | | |
| Fliesstext | 1.0625 bis 1.125 | | | 1.125 bis 1.25 |
| Nebentext, Kurzzeile | 0.9375 | | | |
| Label, Navigation, Knopf | 0.875 (Knopf ab 1024: 1) | | | |
| Kleinst (Sprachname, Hinweis) | max(.8125rem, 12px) | | | |

## Adaptives rem-Raster (Kern des Systems)
- 1440 px ist die Designbasis (16 px).
- 768 bis 1023 px: `html { font-size: 2.083333vw }` (skaliert mit der Breite).
- unter 768 px: `max(14px, 4.102564vw)` (Basis 390 px Breite, Untergrenze 14 px).
- ueber 1440 px: main.js `fitRoot()` daempft: 16 px x (1 + (Breite - 1440) / 1440 x 0.5).
- Handy quer (Hoehe <= 500 px): Header 3rem statt 4.0625rem, blendet beim Runterscrollen aus.

## Breakpoints
640 · 768 (MD) · 1024 (LG) · 1440 (XL). Touch-Regeln: `(max-width: 1024px), (pointer: coarse)` mit Tap-Zielen >= 40 px
(Knoepfe mobil 44 px). Getestet wird 320 bis 1920.

## Seitenraster und Masse
- Seitenrand: 1rem (Handy) · 1.5rem (Tablet, 1024) · 2rem (ab 1440). Kontakt und Karten 2.5rem ab 1440.
- Header: 4.0625rem hoch (65 px), Zellen mit Linie links: Logo 10.3125rem, Sprache 5.125rem, Knopf 11.625rem (1440).
- Inhaltsbreite Unterseiten und Team-Zeilen: max 64rem; Textkopf max 46rem.
- Kontakt-Schiene: 15rem (768), 17.625rem (1440).
- Sektionen ab 1024: mindestens eine Bildschirmhoehe (100vh / 100lvh).

## Abstaende (tatsaechlich verwendete Werte, Haeufigkeit im CSS)
1rem (63x) · 1.5rem (52x) · 2rem (35x) · .5rem (27x) · .75rem (26x) · 2.5rem (18x) · 1.25rem (8x) · .25rem · 3rem ·
3.5rem · 4rem · 6rem (Sektionsabstand oben). Vorschlag fuer die Skala im Designsystem:
`0.25 · 0.5 · 0.75 · 1 · 1.5 · 2 · 2.5 · 3.5 · 6 rem` (4, 8, 12, 16, 24, 32, 40, 56, 96 px).
Es gibt dazu viele Einzelmasse fuer die Bildbuehnen (z. B. 20.8125 x 25.5rem); die gehoeren zu den Komponenten, nicht zur Skala.

## Radius, Linien, Schatten
- Radius: 0 fast ueberall. `--button-radius: .125rem` nur Menue-Knopf und Consent-Knopf. Punkte rund (50 %).
- Linien: 1 px **durchgezogen** (seit 15.10.2026, vorher gestrichelt), Farbe `--rule` bzw. `--border-on-*`.
- Schatten: keine. Ausnahme Textschatten des Hero-Titels auf dem Handy (Lesbarkeit im Gegenlicht).
- Fotos: randlos, kein Radius, kein Schatten.
