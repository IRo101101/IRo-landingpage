# 03 Komponenten (Inventar aus r1)

Klassen aus `styles.css`, Verhalten aus `main.js`. Screenshots: `screens/` (Desktop 1440 x 900, Handy 390 x 844, DE).

## Grundbausteine (Primitive)
| Baustein | Klasse | Aussehen und Verhalten |
|---|---|---|
| Punkt / Eckmarker | `.mk--tl/tr/bl/br` | 4 x 4 px, rund, Fuellung `--mk-bg`, Rand 1 px `--mk-bd`, 2 px nach aussen; Hover: wandert 3 px diagonal (Feder CORNER) |
| Linie | `.hero__rule`, `border 1px solid var(--rule)` | 1 px durchgezogen, Weiss 30 bis 40 % bzw. Black 40 % |
| Rahmen-Knopf | `.dbtn`, `.dbtn--light` | 1 px Rahmen, Text .875 bis 1rem, Innenabstand 1 x 1.5rem (1440), kein Radius; Hover: Signal Green fuellt von unten (auf hell Carbon Black), Text rollt hoch und wird schwarz |
| Aktuell-Knopf | `.dbtn--news[data-attn]` | wie .dbtn plus Signal-Green-Punkt; Varianten puls / atem / glanz, gewaehlt: glanz (21.11.) |
| Header-Knopf | `.hdr__action` | gefuellt Weiss (auf dunkel) bzw. Carbon Black (auf hell), mit Pfeil |
| Schwarzer Knopf im Foto | `.about__btn`, `.card__btn` | Carbon Black, weisser Text, 1 x 1.5rem |
| Consent-Knopf | `.cbtn`, `.cbtn--solid` | klein, Radius .125rem; «Akzeptieren» Signal Green |
| Pfeil-Link | `.al` | Zeile mit Text links, Pfeil rechts, Linie oben/unten; Pfeil tauscht beim Hover (SwapArrow) |
| Roll-Label | `.roll`, `.roll__a/b` | Text rollt beim Hover nach oben, zweite Zeile kommt nach |
| Pfeil | `.swap` | 10 x 10 px SVG, im Knopf um 90 Grad gedreht |
| Nummern-Praefix | `.pstep__n`, `.trow__eyebrow` | «01 //  Vision», Nummer klein und gedaempft |
| Kicker / Eyebrow | `.eyebrow` | kurze Zeile ueber dem Titel, .875rem, z. B. «IdeeRoth AG · Swiss» |
| Aufzaehlung | `li::before` | runder Punkt 6 px, Carbon Black mit Rand |
| Wort-Engine | `.words`, `.w`, `.w__i` | jedes Wort in eigener Maske, steigt nacheinander ein |
| Logo-Masken | `.logo-mark`, `.logo-lock`, `.logo-word`, `.logo-tile` | PNG als Maske in currentColor |
| Badges | `.badge--nafems`, `.badge--lehrbetrieb` | Maske Grau #C4C8CC, Hover Fresh Mint |

## Seitenteile
| Teil | Klasse | Kern |
|---|---|---|
| Header | `.hdr`, `.hdr__cell` | 65 px, Zellen mit Linie links und Punkten, Thema hell/dunkel/versteckt je Sektion, unter 1024 Milchglas |
| Sprachwahl | `.lang`, `.lang__panel` | DE/EN gross, Sprachname normal, aktiver Name Signal Green |
| Mobiles Menue | `.menu` | schwarz, Pfeil-Links, Knopf unten |
| Ladepanel | `.pre` | Standard: IRo-Zeichen fuellt sich von unten, Prozent in Signal Green (Variante mit Fotokarten: `?lade=fotos`) |
| Hero | `.hero` | Vollbild-Foto mit Schleier, Titel links oben, Linie mit Intro und drei Kennzahlen, Knoepfe links unten, Schlusszeile rechts unten |
| Unternehmen | `.about` (Layout U-A) | Kicker und Titel mittig, Hochformat-Foto mittig mit Bildwechsel, Themen links (aktiv schwarz, andere gedaempft), Mission rechts |
| Kompetenzkarten | `.card` (K-A, K-B) | vier gleich hohe Fotokarten, Titel plus Kurzzeile unten, Klick oeffnet Tafel mit Text und Link zum Schritt |
| Prozess | `.process`, `.pstep` | fuenf grosse Schritte, aktiver scharf ueber gedrehtem Foto, andere weich (45 %, 2.5 px Unschaerfe), Caption mit Ergebniszeile, Leiste 01 bis 05 mobil |
| Team-Zeilen | `.trow` | Fresh-Mint-Kaesten: Nummer, Name, Text links, Punkteliste rechts; max 64rem |
| Kontakt / Abspann | `.contact`, `.rail` | Foto vollflaechig, schwarze Schiene links (Logo-Kachel, Pfeil-Links, Badges, Adresse), Aufruf und Knoepfe rechts unten, Rechtszeile mit «|» |
| Unterseiten | `.sub`, `.srow` | heller Grund, nummerierte Zeilen wie Team, Text 17 px / 1.5 |
| Inserat | `.sub .job` | Rahmen 1 px, Weiss 35 % Flaeche |
| Footer Unterseiten | `.subfoot` (B-4) | dunkles Band, vier Spalten ohne Linien, Linie mit zwei Punkten ueber der Rechtszeile |
| Consent-Banner | `.consent` | schwarze Karte unten mittig, max 44rem |
| Routen-Links | `.routes` | Kontaktseite, Google Maps, SBB, Faehre |

## Zustaende, die jedes Bauteil hat
Ruhe · Hover (Maus) · Fokus (Ring 2 px, Abstand 3 px; dunkel Signal Green, hell Carbon Black) · aktiv/aktuell
(`aria-current`) · reduzierte Bewegung (alles steht, Titel statisch) · Windows-Kontrastmodus (Masken bleiben sichtbar).

## Vorschauseiten mit verworfenen und gewaehlten Varianten (Nachschlagewerk)
`r1/vorschau-layouts.html` (U, K, T), `vorschau-footer.html` (B-1 bis B-4), `vorschau-logo.html` (L-1 bis L-4),
`vorschau-standort.html` (S-1 bis S-3), `vorschau-uebergaenge.html` (Bildwechsel), `vorschau-fotos.html`,
`vorschau-aktuell.html` (Knopf A bis C). Live: https://iro101101.github.io/IRo-landingpage/r1/
