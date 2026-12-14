# 01 Farben und Tokens (Stand Website r1, Cache-Version 20261121a)

Quelle: `r1/assets/css/styles.css`, Block `:root` (Kopie in `quellen/`). Maschinenlesbar: `tokens.json`, `tokens.css`.

## Grundfarben

| Name | Hex | RGB | CSS-Token | Rolle |
|---|---|---|---|---|
| Carbon Black | #111418 | 17, 20, 24 | `--black`, `--fg` | dunkler Grund, Text auf hell, Knopf auf hell |
| Ice Mint | #E7FFF2 | 231, 255, 242 | `--light` | heller Grund, Logo-Kachel auf dunkel |
| Fresh Mint | #B7F3D0 | 183, 243, 208 | `--raised`, `--link-hover-dark` | Flaechen auf hell (Zeilen), Link-Hover auf dunkel |
| Signal Green | #25C77A | 37, 199, 122 | `--accent`, `--link-hover-light` | Akzent sparsam: Knopf-Fuellung beim Hover, Prozent, Fokus auf dunkel, «Akzeptieren», Link-Hover auf hell |
| Steel Gray | #707981 | 112, 121, 129 | `--steel` | Nebentext (auf der Website meist als Transparenz) |
| Weiss | #FFFFFF | 255, 255, 255 | `--white` | Text auf dunkel, Header-Knopf auf dunkel |

Nebenfarben (nicht als Token, im Code fest):
- #1A1F25 Bildplatzhalter auf dunkel (Ladekarte, Kartenmasken, Kontaktfoto)
- #CFE8DA Bildplatzhalter auf hell (Unternehmen, Team)
- #C4C8CC Badges (NAFEMS, Lehrbetrieb) in Ruhe

Nur PowerPoint (Kundenentscheid 15.10.2026): Rot #B8463A (Ampel, Schutzvermerk-Label), Orange #E2A33D (Ampel),
Grau #C4C8CC als accent4. Fresh Mint dort nur fuer Freigabe-Labels.

## Abgeleitete Toene (Transparenzen)

Auf dunklem Grund (Weiss):
| Token | Wert | Verwendung | fest gerechnet auf Carbon Black |
|---|---|---|---|
| `--on-inverse-muted` | rgba(255,255,255,.55) | Nebentext, Nummern, Labels | ca. #95979A |
| `--on-inverse-faint` | rgba(255,255,255,.52) | sehr leiser Text | ca. #8F9193 |
| `--on-inverse-meta` | rgba(255,255,255,.60) | Rechtszeile, Kicker | ca. #A0A2A3 |
| `--border-on-inverse` | rgba(255,255,255,.40) | Rahmen Knopf, Linie Hero | ca. #707274 |
| `--border-on-inverse-subtle` | rgba(255,255,255,.30) | Listenlinien, Header-Zellen | ca. #585A5D |

Auf hellem Grund (Carbon Black):
| Token | Wert | Verwendung |
|---|---|---|
| `--on-muted-label` | rgba(17,20,24,.64) | Labels, Kicker (seit 20.11. von .58 auf .64 fuer WCAG AA auf Fresh Mint) |
| `--on-muted-meta` | rgba(17,20,24,.68) | Meta, Aufzaehlungen |
| `--border-on-muted` | rgba(17,20,24,.40) | Rahmen, Linien |

Grund-abhaengige Variablen (werden pro Grund umgeschaltet, `[data-ground="dark|light"]`):
`--mk-bg` (Punktfarbe), `--mk-bd` (Punktrand), `--rule` (Linienfarbe).

Schleier (Scrims):
- Foto mit Text oben: linear von oben Carbon Black 42 % -> 12 % (45 %) -> 0 % (70 %)
- Karten unten: Verlauf 0 -> 45 % plus zwei Unschaerfe-Ebenen (2 px, 4 px) mit Maske
- Kompetenztafel: Carbon Black 86 % plus Unschaerfe 10 px
- Header unter 1024 px: Milchglas, Bodenfarbe 72 % plus Unschaerfe 14 px
- Hover-Flaeche im Sprachpanel: Weiss 6 %

## Regeln zu Farbe
1. Bloecke wechseln zwischen dunkel (Carbon Black) und hell (Ice Mint), nie auf einer Flaeche gemischt.
   Der Boden ist fest (`.ground`) und blendet beim Scrollen weich um (Feder).
2. Gruen nur als Akzent (Punkt, Fuellung, Zahl, Fokus), nie als Flaeche fuer Textbloecke.
3. Signal Green als Schrift auf Ice Mint oder Fresh Mint ist zu schwach (unter 3:1): dort Carbon Black.
   Darum Fokusring auf hell Carbon Black, auf dunkel Signal Green.
4. Textlinks: auf dunkel Hover Fresh Mint, auf hell Hover Signal Green (Kundenregel 09.10.2026).
5. Auswahl (::selection): Signal Green mit Carbon Black.

## Offen fuer das Designsystem
- CMYK- und Pantone-Werte fehlen (Signal Green liegt ausserhalb des Druckfarbraums, mit Druckerei festlegen).
- Abweichung zum alten Office-CD (Skill iro-corporate-design): dort Gruen #00B51A bzw. #06C645 und Century Gothic.
  Das neue Designsystem muss entscheiden, ob es das Office-CD ersetzt (siehe 00-LIESMICH, Schritt 2).
