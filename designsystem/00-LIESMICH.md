# IRo-Designsystem: Grundlagen und Schrittplan (Stand 14.12.2026)

Kundenentscheid 14.12.2026 (F-3): Dieser Ordner im Repository ist die einzige Quelle des Designsystems, das Artifact
«Design System» ist die Ansicht zum Durchklicken und wird von hier nachgefuehrt.
Im Repository liegen nur Texte und Tokens. Logos, Badges, Schriften, Screenshots und PowerPoint stehen im Paket
`designsystem-grundlagen` (Projektordner und Arbeitsordner auf dem Geraet); die Originale im Repo: `r1/assets/img/logo/`,
`r1/assets/img/badge-*.png`, `r1/assets/fonts/`, `_handover/powerpoint/out/`, `_handover/palette.png`.

Alles, was die Website iro.swiss (r1, freigegeben 21.11.2026) gestalterisch ausmacht, als Ausgangslage fuer ein
neues IRo-Designsystem. Nur gelesen und zusammengestellt, an der Website wurde nichts geaendert.

## Inhalt dieses Ordners
| Datei / Ordner | Inhalt |
|---|---|
| `01-farben-und-tokens.md` | Grundfarben, Transparenzen, Schleier, Farbregeln |
| `02-schrift-raster-abstaende.md` | Inter, Groessen je Breakpoint, rem-Raster, Abstaende, Linien, Radius |
| `03-komponenten.md` | alle Bausteine und Seitenteile mit Klassen und Zustaenden |
| `04-bewegung.md` | Federn, Muster, Werte, reduzierte Bewegung |
| `05-logos-bilder-badges.md` | Logo-Dateien und Regeln, Fotos und Bildsprache, Badges, Schriftdateien |
| `06-design-entscheide.md` | alle Gestaltungsentscheide mit Datum, was in alten Unterlagen nicht mehr stimmt |
| `tokens.json` | Tokens maschinenlesbar (Farben, Schrift, Abstaende, Bewegung, Fokus) |
| `tokens.css` | `:root` der Website, unveraendert |
| `assets/` | Logos (PNG), Badges, Inter (woff2 und TTF), Farbtafel, Bilduebersicht |
| `screens/` | Screenshots 14.12.2026: sechs Bloecke und zwei Unterseiten, Desktop 1440 und Handy 390 |
| `powerpoint/` | Vorlage .potx, Anleitung, Beispieldeck als PDF (Design-Anwendung Office) |
| `quellen/` | styles.css r1, Bewegungskonstanten aus main.js, alte Design-Uebergabe (teilweise veraltet), Kurzfassung Archiv |

## Wichtige Befunde
1. Die Website ist die einzige vollstaendige, aktuelle Quelle. `DESIGN-HANDOVER.md` (30.09.) ist teilweise veraltet
   (gestrichelte Linien, eckige Marker, Versalien).
2. Es gibt zwei Erscheinungsbilder: Website und neue PowerPoint (Inter, Signal Green #25C77A) gegenueber dem alten
   Office-CD im Skill iro-corporate-design (Century Gothic, Gruen #00B51A bzw. #06C645). Das neue Designsystem muss
   das klaeren.
3. Luecken: kein Logo als Vektor (nur PNG-Masken), keine Schutzzone und Mindestgroesse, keine CMYK/Pantone-Werte,
   keine feste Abstandsskala (viele Einzelmasse), keine Icon-Sammlung (nur Pfeil und Winkel), keine Kontrasttabelle.

## Schrittplan
1. **Rahmen festlegen** (Entscheide U, C, F, siehe unten): Umfang, Verhaeltnis zum alten Office-CD, Form.
2. **Bestand bestaetigen**: Farben, Schrift, Linien, Punkte, Bildsprache aus 01 bis 05 durchgehen, Abweichungen markieren.
3. **Luecken schliessen**: Logo als SVG nachzeichnen, Schutzzone und Mindestgroesse, CMYK/Pantone mit der Druckerei,
   Abstandsskala (Vorschlag 4 bis 96 px), Kontrasttabelle, kleine Icon-Sammlung im Linienstil.
4. **Tokens festschreiben**: `tokens.json` als einzige Quelle, daraus CSS fuer die Website und das Farbschema fuer Office.
5. **Komponenten dokumentieren**: je Baustein Vorschau, Varianten, Zustaende, Do und Don't, DE/EN-Beispieltext.
6. **Anwendungen ableiten**: Website (spaeter auf Tokens umstellen), PowerPoint, Word und Briefpapier, Signatur,
   Drucksachen, Video. Skill iro-corporate-design auf das neue System nachfuehren.
7. **Pflege**: Jeder neue Designentscheid geht zuerst ins Designsystem, dann in Website und Vorlagen.

## Entscheide fuer Schritt 1 (Kuerzel)
- Umfang: entschieden 14.12.2026, U-2 alles (Web, Office, Druck, Video). Die Office-Vorlagen (Word, PowerPoint
  und weitere) werden erst separat angepasst, nicht in diesem Schritt.
- Office-CD: entschieden 14.12.2026, C-1: das neue System ersetzt das alte (Inter, #25C77A ueberall). Der Skill
  iro-corporate-design und die Vorlagen werden separat nachgefuehrt.
- Form: entschieden 14.12.2026, F-3 beides (Repo ist die Quelle, das Artifact die Ansicht)
