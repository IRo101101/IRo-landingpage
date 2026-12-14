# v2 - Vergleich mit dem Video der Musterseite (Stand 08.10.2026)

Grundlage: Video der Northwall-Musterseite (11.3 s, 15 Bilder/s, Browserfenster ca. 1420 px breit,
zweimal geladen), eigene Aufnahme der IRo-Seite (1460 x 980, EN, Mausrad-Scroll), Original-Prompt (Spec),
Code auf Branch `v2-redesign`. Hover-Zustaende zeigt das Video nicht (Mauszeiger ruht).
Wichtig: Das Video laeuft im lg-Layout (unter 1440 px), unsere Aufnahme im xl-Layout - Groessen sind
deshalb nicht 1:1 vergleichbar, Aufbau, Reihenfolge und Zeiten schon.

Legende: [Spec] = Spec nicht eingehalten, [Video] = Video zeigt es, Spec regelt es nicht,
[Bug] = Fehler unabhaengig vom Video, [Entscheid] = Abweichung ist bewusst oder braucht einen Entscheid.
Status: offen / erledigt / verworfen.

Hinweis 08.10.2026: Eine Variante B mit allen Teil-2-Punkten wurde gebaut, gezeigt und verworfen. Der Stand
vom 30.09. bleibt die Basis; die Punkte werden einzeln mit dem Kunden entschieden. Zeiten gelten nach Prompt
(Spec), nicht nach dem Video (Screenshot-Tool, nicht bildgenau).

## Teil 1 - Abweichungen zum Ablauf der Musterseite

### A. Ladepanel und Uebergabe (groesste Wirkung)
1. [Spec] Totzeit nach dem Vollbild: Karte ist nach ca. 0.4 s bildfuellend, Header und Text kommen erst
   0.7 bis 1.0 s spaeter. Ursache: Ausblendung wartet auf die numerische Ruhe der EXPAND-Feder (Nulldurchgang
   bei 1.1 s) statt auf das sichtbare Ankommen. Original: 0.1 bis 0.2 s. Umsetzung: main.js expand() -
   Ausblendung starten, sobald Breite/Hoehe innerhalb 1 px am Ziel sind (Ticker-Check, Fallback 450 ms). Status: offen
2. [Spec] FINALE_HOLD wirkt ca. 1.2 s statt 0.28 s: Hold startet erst nach Feder-Ruhe der Finale-Karte
   (ca. 0.95 s). Umsetzung: Hold ab Austeil-Takt zaehlen (CARD_LEAD + 6 x CARD_INTERVAL + 330 + 280 ms). Status: offen
3. [Video] Anzeige steht ca. 2 s auf "100 %", waehrend das Deck noch laeuft. Original: 100 % faellt mit dem
   Start des Wachsens zusammen. Umsetzung: FINISH erst schalten, wenn dealDone; bis dahin HOLD_AT 0.72;
   check()-Schwelle 0.999 -> 0.995. Status: offen
4. [Entscheid] Original teilt alle fuenf Karten praktisch gleichzeitig aus (innerhalb 0.2 s), Spec sagt
   alle 240 ms. Vorschlag: CARD_INTERVAL 240 -> 70, CARD_LEAD 180 -> 120. Status: offen
5. [Bug] Monogramm-Landung springt bei klassischen Scrollbalken (Windows) um ca. 8 px, weil der Scrollbalken
   erst nach der Messung erscheint. Umsetzung: html { scrollbar-gutter: stable } und Monogramm im rAF neu messen. Status: erledigt in r1 (Gutter)
6. [Bug] Erstes Bild: Monogramm-Basis fehlt (Masken-PNG noch nicht geladen), "LADEN" blitzt vor "LOADING" auf.
   Umsetzung: preload fuer mark-white.png, Readout bis html.js verstecken. Status: offen
7. [Entscheid] Header-Logo: Original zeigt Monogramm plus Wortmarke, bei uns nur das Monogramm.
   Vorschlag: "SWISS"-Wortmarke neben die Marke (Landung bleibt auf der Marke). Status: offen

### B. Header
8. [Video] Gestrichelte Unterkante des Headers ueber die ganze Breite bis zum Button (beide Themen) fehlt
   bei uns auf Desktop (Spec nennt sie nur mobil). Umsetzung: .hdr::after als durchgehende Linie hinter den Zellen, der
   Button deckt sie ab. Status: erledigt in r1 (Kundenentscheid 09.10.2026)
9. [Bug] Deutsch bei 768 bis 1023 px: Navigation ueberlappt Logo- und Sprach-Zelle um 23 bis 27 px.
   Umsetzung: in diesem Bereich gap .75rem und 12 px, oder Burger bis 1023 px. Status: offen
10. [Video] Eckmarker an der linken Fensterkante (Logo-Zelle) gibt es im Original nicht. Umsetzung:
    Logo-Zelle bei Corners() ueberspringen. Status: offen
11. [Video] Pfeil-Glyphe: Original Hakenpfeil (Linie nach unten, dann nach rechts), bei uns Diagonalpfeil;
    gilt fuer Header-Button, Kontakt-Schiene, Karten, Team-Zeile 4. Umsetzung: ARROW_SVG ersetzen, Drehung entfernen. Status: offen
12. [Video] Ausblenden des Headers ueber Kontakt reagiert ca. 2 Bilder spaeter. Umsetzung: Abtastung 80 -> 32 ms. Status: offen

### C. Hero
13. [Spec] Kennzahlen zaehlen unsichtbar hinter dem Ladepanel hoch (Beobachter feuert beim Laden); im Original
    zaehlen sie sichtbar 1.5 s nach der Uebergabe. Umsetzung: Counter manuell am Handoff starten. Status: offen
14. [Spec] Kennzahlen: Wert und Label auf EINER Zeile ("15 years of building"), drei Zeilen rechtsbuendig,
    bei uns sechs Zeilen gestapelt. Umsetzung: .fig__v/.fig__l inline ab 1024 px, Leerzeichen im Markup. Status: offen
15. [Entscheid] Das Video laeuft im lg-Layout: Headline 48 px, Schlusszeile 44 px, Mission 18 px - ruhiger als
    unsere xl-Werte (72 / 72 / 24 px). Vorschlag: xl daempfen: h1 4rem, Schlusszeile 3.5rem, Mission 1.25rem. Status: offen
16. [Video] Abstand der CTA-Boxen 1rem statt .75rem; Kontakt-CTAs gleich. Status: offen
17. [Bug] Drift-Ueberhang: Beim Herausdriften haengen Hero-Foto, Schlusszeile und CTAs 50 px in den
    Unternehmen-Block (Transform auf der Section, kein Clipping). Umsetzung: Flow auf inneren Wrapper,
    section { overflow: clip }. Status: offen

### D. Unternehmen
18. [Spec] Titel kleiner als Spec (lg 2.5 statt 2.75rem, xl 2.875 statt 3.4375rem). Umsetzung: anheben,
    .about__head 40rem, Kollision mit Foto-Rahmen in DE und EN pruefen. Status: offen
19. [Bug] Mission-Text laeuft bei 1440 ueber das Foto (6 Zeilen DE, 5 EN; der Einzug deckt nur Zeile 1).
    Umsetzung: Text auf 3 Zeilen kuerzen oder 1.25rem / 26rem. Status: offen
20. [Video] "Ueber uns"-Button ist im Video immer sichtbar, bei uns ab 1440 nur bei Hover. Umsetzung: immer sichtbar. Status: offen

### E. Kompetenzen (Karten)
21. [Entscheid] 4 statt 3 Karten (Kundenentscheid). Bei 4 Karten Proportionen des Originals nachbilden:
    .card 21rem / .card--tall 27rem (xl 22 / 29rem), MASK_STAGGER 180 -> 120. Status: offen
22. [Bug] Schmale Karten schneiden Gesichter an (09, 11, 14). Umsetzung: object-position je Karte. Status: offen
23. [Bug] Explore-Button zwischen 769 und 1439 px nie sichtbar (weder Hover noch fest). Umsetzung: unter 1440
    fest sichtbar wie beim About-Rahmen. Status: erledigt in r1 (16.10.2026, mit K-B)

### F. Leistungen / Prozess
24. [Spec] Schrittzeile "01 / Idee" im Original in EINER Groesse, regular, weiss; bei uns kleine graue Nummer
    plus fetter Name. Umsetzung: .pstep__n erbt Groesse/Farbe, .pstep font-weight 400, Leerzeichen im Markup. Status: offen
25. [Spec] Caption klebt an der gedrehten Buehne (top 50 % + 15.5rem statt 18.875rem). Umsetzung: Spec-Wert,
    .process min-height 50rem. Status: offen

### G. Team
26. [Video] Titel und Intro steigen ein, waehrend der Boden noch Carbon Black ist (schwarz auf schwarz).
    Umsetzung: Woerter erst starten, wenn der Titel die Viewport-Mitte erreicht (rootMargin -45 %). Status: offen
27. [Bug] Zeilen-Stagger (index x 220 ms) laesst spaete Zeilen zu lange unsichtbar: Zeile 4 in der Aufnahme
    nie zu sehen. Umsetzung: Stagger nur fuer gleichzeitig sichtbare Zeilen. Status: offen
28. [Video] Bio, Zitat und Aufzaehlungen sind von der Zeilen-Einblendung entkoppelt (Zeile scharf, Text tippt
    spaeter; Zitat sofort). Umsetzung: Words/Inview mit watch: row und gestaffelten Delays. Status: offen
29. [Video] Eckmarker an den Team-Zeilen gibt es im Original nicht. Vorschlag: nur an Zeile 4 (Link). Status: offen
30. [Bug] tabindex="0" auf drei nicht-interaktiven Zeilen (tote Tabstopps). Status: offen
31. [Bug] "Better products for life." ohne data-en (Claim? dann bestaetigen). Status: offen
32. [Spec] Team-Intro oben statt unten buendig mit dem Titel (lg: bottom 0). Status: offen

### H. Kontakt
33. [Bug] Legal-Zeile und CTAs auf hellem Pflaster kaum lesbar (unter 3:1). Umsetzung: Scrim unten auf der
    Sektion, Legal/Copyright auf 80 % Weiss. Status: offen
34. [Video] Badges erscheinen ohne Einblendung, waehrend die Links staffeln. Umsetzung: Inview + 260 ms. Status: offen
35. [Bug] Kontakt-Titel bricht mit Witwe ("... your / project."). Umsetzung: max-width 27rem. Status: offen
36. [Video] CTAs erscheinen 730 ms nach Vollbild. Umsetzung: Titel + 100, CTAs + 260 ms. Status: offen

### Beim Browsertest (08.10.2026) zusaetzlich gefunden, gilt fuer den aktuellen Stand
37. [Bug] Unternehmen mobil/tablet: Titel, Foto und Mission kleben ohne Abstand aneinander (das `gap` auf
    `.about` greift nicht, weil `.about__band` das einzige Kind ist). Status: offen
38. [Bug] Prozess unter 768 px: Die Schrittliste liegt hinter dem Foto und ist praktisch unlesbar. Status: offen
39. [Bug] Kartenklick auf Desktop: Beim Scrollen zum Ziel laeuft die Schrittliste unter dem ruhenden Mauszeiger
    durch, ein Hover waehlt dann einen anderen Schritt (nur relevant, falls Karten auf Schritte springen). Status: offen
40. [Bug] Header 768 bis 1023 px (DE): Navigation ueberlappt die Sprach-Zelle, sobald ein Label laenger wird. Status: erledigt in r1
41. [Bug] Sprung am Ende des Ladens (Kunde 09.10.): Das Hero-Foto stand 5 % tiefer als die Finale-Karte, weil die
    Hero-Parallaxe ihren Scrollweg am 130 % hohen Fotolayer mass (Anfang schon ueber dem Viewport, Fortschritt 0.23
    bei Scrollposition 0 statt 0). Beim Ausblenden des Panels rutschte das Bild um ca. 49 px (1440) bzw. 58 px (1920).
    Dazu auf Windows: klassischer Scrollbalken erscheint erst bei der Freigabe, Seite wird 17 px schmaler, Foto wird neu
    eingepasst. Umsetzung: Scrub mit Referenzelement (Buehne) statt Layer, html { scrollbar-gutter: stable }. Status: erledigt in r1
42. [Bug] Unternehmen ab 1024 px (Kunde 09.10., Screenshot): Titel laeuft bei kurzen Fenstern ins Foto, weil das Band
    auf 100 % Hoehe zentriert war und der Rahmen von der Mitte aus positioniert wurde, der Titel aber von oben; bei
    1366 x 768 mit 125 % Windows-Skalierung (1093 x 614 CSS-px) oder 150 % lagen Titelzeile 2 und Foto uebereinander.
    Umsetzung: Band im Fluss (Titel oben, Rahmen mit Liste und Mission zentriert im Rest, min 1.5rem Luft), Sektion
    waechst bei Bedarf ueber 100vh. Abstand Titel zu Foto fest 2rem (wie seitlich zum Foto), Ueberschuss ueber dem
    Titel und unter der Fotogruppe (Kundenwunsch 09.10.: Titel und Foto bleiben zusammen). Status: erledigt in r1
43. [Bug] Kompetenzen ab 1024 px bei breiten, kurzen Fenstern (1920 x 700, 2200 x 800, 2560 x 800): Die Kartenreihe
    (absolut, Hoehe in rem, Root-Schrift waechst ueber 1440 px mit) ragte unter der 100vh-Sektion in den Prozessblock.
    Gefunden mit dem Raster 10 Breiten x 4 Hoehen x DE/EN. Umsetzung: Reihe im Fluss, Sektion min-height 100vh und
    waechst. Status: erledigt in r1
    Raster-Ergebnis sonst: keine ungewollte Ueberlappung von Text und Foto (Unternehmen, Team, Prozess) in DE und EN.
44. [Bug] Anker nach oben landen zu tief (Kunde 09.10.: Logo in der Kontakt-Schiene fuehrt nicht ganz nach oben): Der
    Flow-Scrub verschiebt verlassene Bloecke um bis zu 50 px nach unten, Lenis mass das Ziel am verschobenen Block.
    Umsetzung: scrollToHash nimmt die Layout-Position (offsetTop-Kette). Gilt fuer alle Anker (Header-Logo, Navigation,
    Burger-Menue, Kontakt-Schiene, Hero-CTAs, Karten). Status: erledigt in r1
45. [Kunde 09.10.] Header unter 1024 px als Milchglas statt deckend (Bodenfarbe 72 % plus Unschaerfe 14 px); am
    Desktop bleibt er wie im Prompt ohne Hintergrund. Status: erledigt in r1
46. [Kunde 09.10.] Unterseiten (Karriere, Impressum, Datenschutz) im Stil der Team-Zeilen: nummerierte Zeilen
    "0N //  Seitenname", Abschnittstitel links, Text rechts, mobil gestapelt, Breite 64rem, Einblenden wie die
    Team-Zeilen. Inserat unveraendert. Status: erledigt in r1
47. [Bug] "Ueber uns"-Button im Unternehmen-Foto erschien ab 1440 px nur beim ersten Hineinfahren (Kunde 09.10.): Der
    neue Fotowechsel (PhotoSwap) hob jedes eintretende Foto eine Ebene hoeher (z-index 2, 3, 4 ...), nach zwei bis drei
    Wechseln lagen die Fotos ueber dem Button (Ebene 3); der Button wurde zwar eingeblendet, war aber verdeckt und die
    Maus traf das Foto. Umsetzung: Fotos belegen fest nur Ebene 0 bis 2 (eintretend 2, aktuell 1, uebrige 0), Schleier 3,
    Button und Themenliste 4. Gedacht ist: ab 1440 px mit Maus erscheint der Button bei jedem Hineinfahren und
    verschwindet beim Verlassen; unter 1440 px und auf Touch-Geraeten ist er immer sichtbar (vgl. Punkt 20). Status:
    erledigt in r1
48. [Kunde 09.10.] Footer der Unterseiten wirkt verloren (Screenshot: drei Inseln Logo / Links / Kontakt ueber die
    volle Breite, ab 1600 px viel Leere; die Schlussseite der Startseite dagegen stimmig). Der Prompt kennt nur den
    Abspann des Einseiters, der Unterseiten-Footer ist unsere Zugabe (seit dem ersten v2-Commit). Entscheidungsseite
    `r1/vorschau-footer.html`, erste Runde: F-A (Kontaktblock der Startseite, kuerzer), F-B (dunkles Band auf 64rem mit
    Schlusszeile und Buttons), F-C (nur Rechtszeile). Kundenentscheid 09.10.: Richtung F-B, Vorbild Footer von
    mediawork.ch (drei gleich breite Textspalten auf Seitenbreite, keine Linien, keine Buttons, Firmenname fett),
    ohne "Sprechen wir ueber Ihr Projekt." und ohne die zwei Buttons, mit Logo, NAFEMS und "Wir bilden aus".
    Zweite Runde auf der Seite: B-1 wie Vorbild (Gemischtschreibung 1.0625rem, Logo und Adresse / Abschnitte / Badges und
    Rechtliches, Copyright unter der Adresse), B-2 im Stil der Site (Versalien .875rem, Logo und Badges / Abschnitte /
    Adresse, Rechtszeile unten wie heute), B-3 hell (Anordnung B-1 auf Ice Mint, Haarlinie oben, Badges in Anthrazit).
    Alle ab 768 px drei Spalten in 64rem, darunter eine Spalte. Kundenentscheid 09.10. (zweite Runde): B-2, schwarzer
    Footer im Stil der Site. Eingebaut auf karriere, impressum, datenschutz (`.subfoot__inner` Grid 3 Spalten ab 768,
    `.subfoot__brand` Logo und Badges, `.subfoot__links` schlichte Versal-Links, `.subfoot__details` Adresse, Telefon,
    Mail, `.subfoot__bottom` Rechtszeile; aktive Seite mit aria-current). Status: erledigt in r1
50. [Kunde 09.10.] Hover-Regel fuer Textlinks: Die gruene Hover-Farbe der Footer-Links (B-2) gilt fuer alle normalen
    Textlinks der Site: auf dunklem Grund Fresh Mint, auf hellem Grund Signal Green (Fresh Mint waere auf Ice Mint und
    in den Fresh-Mint-Zeilen unsichtbar). Umgesetzt fuer Telefon, Mail und Adresse in der Schiene, Rechtszeile der
    Startseite (Roll-Effekt bleibt, dazu Gruen), Footer der Unterseiten, Links im Fliesstext der Unterseiten (vorher
    Steel Gray), Link im Consent-Banner. Unveraendert: Pfeil-Links (Schiene, Menue, "Zur Lehrstelle"), Buttons, Header-
    Navigation, Sprachwahl. Regel in CLAUDE.md (Inhalt / Wording). Status: erledigt in r1
51. [Kunde 09.10.] Rechtszeile: Trenner gerader Strich "|" statt Schraegstrich (Startseite und Footer der Unterseiten,
    Trenner bleibt gedaempft). Auf der Startseite kein Hochschnappen (RollLabel) mehr fuer Impressum / Datenschutz /
    Cookie-Einstellungen, nur noch der Farbwechsel wie bei allen Textlinks. Status: erledigt in r1
52. [Kunde 09.10.] Footer B-2 gefaellt nicht hundertprozentig: Kompetenzen / Unternehmen / Leistungen und Team /
    Karriere / Kontakt sollen je eine Spalte bilden (vierspaltig), und statt der weissen Haarlinie unten das Corporate
    Design des Headers (gestrichelte Linien aussen und zwischen den Spalten, Punkte an den Kreuzungen). Vorschlag B-4
    auf `r1/vorschau-footer.html` (Raster mit .mk-Punkten wie die Header-Zellen, Rechtszeile als eigene Zeile im Raster;
    768 bis 1023 px zwei mal zwei, mobil eine Spalte mit gestrichelten Trennlinien). Kundenentscheid 09.10. (dritte
    Runde): B-4 ohne Rahmen und Spaltenlinien; Kundenkorrektur gleicher Tag: die gestrichelte Haarlinie mit zwei Punkten
    liegt waagrecht ueber der Rechtszeile und trennt Copyright, Impressum | Datenschutz | Cookie-Einstellungen vom Rest
    (wie frueher die weisse Linie). Eingebaut auf karriere, impressum, datenschutz (`.subfoot__inner` Grid 1.25fr 1fr
    1fr 1.25fr ab 1024, 2 x 2 ab 768; `.subfoot__bottom` border-top dashed mit .mk-Punkten tl/tr, Copyright links,
    Links rechts, mobil gestapelt). Status: erledigt in r1
53. [Kunde 09.10.] Das Original-Logo iro.swiss (Kachel mit Marke als Ausschnitt, SWISS darunter) ist nirgends zu sehen:
    Abspann der Startseite und Footer der Unterseiten zeigen nur die weisse Wortmarke, die Kachel geht auf Schwarz
    unter (der isolierte Header-Mark bleibt). Entscheidungsseite `r1/vorschau-logo.html`: Kachel in CSS nachgebaut
    (Proportionen 1912 x 1528, Marke 9.5 / 44.5 %, 81.9 % breit, SWISS 15 % hoch, Abstand 5 %), Varianten L-1
    Originalkachel Schiefer #233540, L-2 Signal Green mit Marke als Ausschnitt, L-3 Carbon Black mit gestrichelter Linie
    und Punkten (Raster), L-4 Ice Mint. Schienen-Links ruecken 2rem tiefer (9rem). Kundenentscheid 09.10.: L-4 auf Basis
    des Original-Logos (Maske `assets/img/logo/tile-white.png`, 800 px aus `_handover/logo/logo-original-iro-swiss.png`,
    identisch mit dem erneut gelieferten Logo), `.logo-tile` 5.5 x 5.5rem in currentColor: Kachel und SWISS Ice Mint,
    Marke als Ausschnitt zeigt den Grund, Hover Fresh Mint, Klick zur Startseite (Footer index.html, Abspann #top).
    Eingebaut im Abspann der Startseite (Schienen-Links auf 9rem) und im Footer der Unterseiten. Status: erledigt in r1
54. [Kunde 09.10.] Badges NAFEMS Member und "Wir machen Profis": beim Hover gruen wie die Textlinks. Umsetzung: PNG als
    CSS-Masken `.badge--nafems` / `.badge--lehrbetrieb` in currentColor (Grau #c4c8cc), Hover Fresh Mint ueber den
    umschliessenden Link; Abspann der Startseite und Footer der Unterseiten. Status: erledigt in r1
55. [Gegenpruefung 09.10.] Nach dem Einbau von Footer B-4, Logo-Kachel und Badges (drei Reviewer: Regeln und Markup,
    Responsive, Barrierefreiheit): Vorschauseiten zeigten die Footer-Varianten durch die geaenderten Basisklassen anders
    (vorschau-footer.css stellt sie wieder her), fehlende englische aria-labels (Footer-Navigationen, Badge-Links und
    -Gruppen mit data-en-label, Gruppen mit role="group"), Cache-Version (20261009b), Masken im Windows-Kontrastmodus
    (forced-color-adjust: none fuer Logo und Badges), Trenner "|" nicht mehr Teil von Linkname und Klickflaeche
    (content-Alt-Syntax, pointer-events none), Consent-Banner faengt keine Klicks mehr neben der Karte (pointer-events),
    Fokus-Farbe auf allen Textlinks wie der Hover. Status: erledigt in r1
49. [Kunde 09.10.] Standortangabe mit Karte fehlt in v2 (v1 hat eine Leaflet-Karte im Kontaktblock). Recherche 09.10.:
    Der Prompt (Northwall, GetLayers) kennt keinen Standort- oder Kartenblock, die GetLayers-Bibliothek hat keine
    Kontakt- oder Kartensektion; Premium-Agenturseiten loesen den Standort typografisch (Adresse plus "Route planen")
    oder mit einer selbst gezeichneten, einfarbigen Lageplan-Grafik. Die Live-Site v1 ist seit 25.09.2026 kaputt:
    CARTO liefert Rasterkacheln ohne Schluessel nur noch als Wasserzeichen "API KEY REQUIRED" (Marker, Zoom und Link
    "In Maps oeffnen" laufen weiter); zudem gehen die Kachelabrufe ohne Einwilligung an einen US-Anbieter, den die
    Datenschutzerklaerung nicht nennt. Vorschlaege fuer v2 (alle ohne externe Skripte, ohne Schluessel, ohne
    Drittanfrage bis zum Klick): S-1 statisches, selbst gehostetes Kartenbild in Carbon Black mit Signal-Green-Pin
    (aus OpenStreetMap-Daten oder swisstopo gerendert, Quellenangabe daneben), S-2 gezeichneter einfarbiger Lageplan
    als SVG (Hafen, Uferlinie, Hafenstrasse, Bahnhof), S-3 Zwei-Klick-Karte (Platzhalter, nach Klick Leaflet lokal
    mit CARTO-Schluessel oder swisstopo). Platz: Kachel in der Schiene ueber der Adresse (Startseite) bzw. in der
    Adressspalte des Footers (Unterseiten), Klick oeffnet Google oder Apple Karten. Entscheidungsseite
    `r1/vorschau-standort.html` (09.10.): je Variante Abspann der Startseite (50rem, Kachel in der Schiene zwischen
    Badges und Adresse, 12 x 7.5rem ab 768, 13.6875 x 8.55rem ab 1440, mobil volle Breite) und Footer B-1 (Kachel in
    Spalte 1 unter der Adresse). Kartenbild und Lageplan aus OpenStreetMap-Daten (overpass.osm.ch) selbst gerendert,
    Ausschnitt 800 x 500 m, Beschriftung nur Hafenstrasse, Bahnhof, Hafen. Kundenentscheid 09.10.: keine Kachel in der
    Schiene, stattdessen eigene Kontaktseite (Punkt 56); die Vorschauseite bleibt als Nachschlagewerk. Status: erledigt
56. [Kunde 09.10.] Eigene Kontaktseite `kontakt.html` wie Karriere: Kontaktadresse mit Ansprechperson und Buttons, Karte
    vom Geoportal des Bundes (map.geo.admin.ch, swisstopo, Zoom 9, graue Karte, OeV-Haltestellen, Marker Hafenstrasse 62,
    Mausrad nur mit Ctrl/Cmd), Ladeverhalten A (laedt, sobald der Kartenbereich im Fenster sichtbar wird, vorher keine
    externe Anfrage; auf grossen Bildschirmen liegt er bei Scrollposition 0 schon im Fenster, die Karte laedt dann direkt
    beim Aufruf - Texte auf der Kontaktseite und im Datenschutz sagen das so), Routen-Links Google Maps / Apple Karten /
    SBB-Fahrplan (DE/EN), Anreise mit Auto, Bahn und Bus, Faehre ab Friedrichshafen, Eingang und Anlieferung; fehlende
    Fakten als Platzhalter [[...]]. Datenschutz Abschnitt 11 "Karte und Routenplanung" (Bundes-Link DE/EN). Navigation,
    Menue, Footer und Schiene verlinken Kontakt auf die neue Seite. CSP: r1/.htaccess mit frame-src map.geo.admin.ch.
    Gegenpruefung 09.10. (Tastatur, Kontrast): Unterseiten-Buttons fuellen sich auch bei Tastaturfokus, Fokusring auf
    hellem Grund schwarz. Anreise-Texte 10.10. nach Kundenangaben ausformuliert (drei Anfahrten ueber den Hubkreisel:
    Amriswil/Weinfelden, Zuerich via Ausfahrt Kreuzlingen Sued und H13, Osten via Verzweigung Meggenhus und A23;
    oeffentliche Parkplaetze oder Anruf fuer die Schranke; Fussweg vom Bahnhof, der Faehre und den Kursschiffen unten am
    Hafenbecken entlang; Eingang Westseite, Hochparterre, Buero im Gebaeude des Restaurants Panem); Strassennamen und
    Ausfahrten aus OSM/OSRM, Wikipedia (A7, A23) und faehre-bodensee.de belegt (`_handover/recherche/anreise_facts.md`), keine
    Platzhalter mehr. Kunde 10.10.: Zeile "Route und Fahrplan" mit Google Maps zuerst (Ziel IdeeRoth AG eingetragen),
    Apple Karten mit Ziel inkl. Firmenname (Legacy-URL daddr), SBB-Fahrplan, neu Faehrfahrplan (Seite der Faehrbetreiberin)
    und Hinweis zum Startort; "Mit dem Schiff" mit Stundentakt (Ankunft Minute 06) und Winterhinweis. Gegenpruefung 10.10.
    (12 Pruefberichte, OSM/OSRM/swisstopo/romanshorn.ch): Rorschach faehrt direkt auf die A23, Ende der Autostrasse links
    auf die H13; Bahnhof -> Hafenseite durch die Personenunterfuehrung (kein Hoehenunterschied); Panem steht schraeg
    rechts gegenueber dem Quai-Ende; Parkplatz See 2 (Panem) direkt neben dem Haus, 7 bis 18 Uhr gebuehrenpflichtig,
    Hafenstrasse Blaue Zone; Eingang Westseite bei der Zufahrt mit der Schranke. Zukunft: Tiefgarage Hafenpromenade
    (Abstimmung 14.06.2026) ersetzt die oberirdischen Parkplaetze am See, Text dann anpassen. Falls vor einer
    Nutzerhandlung gar nichts Externes laden soll, waere Klick-zum-Laden (wie S-3) die Alternative zu A. Status: erledigt in r1
57. [Kunde 15.10.] Duenne durchgezogene Linie statt gestrichelter Haarlinien, Vorbild die schmale Linie im Hero
    (`.hero__rule`, 1 px, Weiss 40 %): Header-Unterkante und Zellenlinien, Buttons `.dbtn` und `.cbtn`, Sprachpanel,
    Lehrstellen-Inserat `.job`, Footer-Haarlinie `.subfoot__bottom`, Consent-Banner. Farben und Staerke unveraendert
    (1 px, `--rule` bzw. `--border-on-*`), nur `dashed` -> `solid`; .mk-Punkte bleiben. Cache-Version 20261015.
    Entscheid kam aus der PowerPoint-Vorlage (dort dieselbe Linie fuer Haarlinien, Tabellen und Rahmen).
    Vorschauseiten (vorschau-*.css) unveraendert, sie gehen nicht live. Status: erledigt in r1
58. [Kunde 15.10.] Punkte statt Rechtecke: Eckmarker `.mk` und Aufzaehlungszeichen (`.sub li::before`, `.trow__side
    li::before`) rund (`border-radius: 50%`), Groesse und Farben unveraendert; Entscheid aus der PowerPoint-Vorlage
    (dort runde Eckmarker und Punkt-Aufzaehlung). Cache-Version 20261015b. Status: erledigt in r1

59. [Kunde 16.10.] Menue M-A: Reihenfolge wie auf der Seite (Unternehmen, Kompetenzen, Leistungen, Team, Kontakt) in
    Header, Burger-Menue, Schiene und Unterseiten-Footer aller fuenf Seiten. Status: erledigt in r1
60. [Kunde 16.10.] Leitsatz U-2 unter "Spezialanbieterin fuer Produktentwicklung": "Aus weniger mehr entwickeln heisst
    fuer uns: weniger Teile, weniger Umwege, weniger Risiko. Wir begleiten Kunden von der ersten Idee bis zur Serie und
    machen ihre Produkte wettbewerbsfaehiger." (EN "For us, developing more from less means ..."). Stichworte ST-A
    bleiben wie sie sind. Status: erledigt in r1
61. [Kunde 16.10.] Leistungen L-4: Kicker "Fuenf Schritte zur Serie" / "Five steps to series production" statt
    "Fuenf Leistungen · Ein Prozess". Status: erledigt in r1
62. [Kunde 16.10.] Kompetenzen K-B mit KL-A: Kurzzeile unter dem Kartentitel; Klick auf die Karte legt den
    Kompetenztext als Tafel ueber das Foto (Feder PANEL 140/24 auf clip-path, Kreuz und Esc schliessen, immer nur eine
    offen), darin der Link zum passenden Schritt (Ideation 01, Entwicklung 04, Simulation 03, Prototyping 05). Texte:
    Ideation = Text des Kunden, Entwicklung E-1, Simulation S-1 (ohne "und nicht erst am Ende", hoechstens zwei
    Antithesen pro Seite), Prototyping P-2; Kurzzeilen aus I-1, E-1, S-1, P-2. Die Karte ist jetzt ein div mit
    button.card__hit statt a. Dazu: "Entdecken" unter 1440 px immer sichtbar (Punkt 23), Kartentitel ab 768 px auf
    gleicher Hoehe, Verlauf unten staerker (.45). Optik zur Freigabe als Screenshots im Projekt
    (website-textrunde/kompetenzkarten-k-b_2026-10-16.png). Cache-Version 20261016. Status: erledigt in r1, freigegeben
    18.10.2026 (Diktat); Simulation-Kurzzeile wieder S-1 "Simulation laeuft bei uns parallel zur Konstruktion."
63. [Kunde 16.10.] Offen aus der Textrunde (Runde 2): Hero-Kennzahlen Zeile 2 und 3 ("20+ Jahre Erfahrung" bleibt,
    "100+ Projekte" und "5 Leistungen unter einem Dach" werden ersetzt), Ergebniszeile pro Schritt (LE-B gewaehlt,
    Wortlaut offen), Zusatzleistungen X-1 bis X-9 als Satz statt Liste, Text zu Diskretion und Kundenvertraulichkeit
    (C-3), Arbeitsweise (C-2), Steckbrief (C-1) nur mit oeffentlichen Angaben: Der Kunde will keine Angaben zu Gruendung,
    Team, Kunden und Referenzen auf der Seite, Branchen hoechstens allgemein. Leistung 01 hat heute denselben Text wie die
    Ideation-Karte; Hero-Intro ("unter einem Dach") und CTA "Unser Prozess" passen nicht mehr zu L-4. Status: erledigt
    mit Runde 2 (Eintraege 66 bis 73)
64. [Review 16.10.] Englisch geglaettet, Deutsch unveraendert: Leitsatz "We guide customers" statt "accompany",
    Kartentexte Entwicklung ("before they reach the customer"), Simulation ("In our projects" statt "With us"),
    Prototyping ("hold your product in your hands", "production tooling"), Leistung 04 ("matures during development and
    not in the customer's hands"). Vision-Zitat in Schweizer Anfuehrungszeichen «». Status: erledigt in r1
65. [Kunde 18.10.] Die ganze Arbeit an der Website laeuft nur noch im Claude-Projekt 0000-iro-website. Das
    Nebenprojekt "Karte und Anfahrt" (Unterhaltung 09.10.) ist uebernommen: Seine Entscheide (swisstopo-Karte statt
    Google, kein Google-Maps-Embed) decken sich mit Punkt 56 und sind in r1 umgesetzt; seine offenen Punkte bezogen sich
    auf die Live-Site v1 und sind fuer r1 erledigt (Ladeverhalten A, Zoom 9, Anreise, Hosting Hostpoint, DE/EN per
    data-en, CSP in .htaccess, Link Cookie-Einstellungen im Footer, theme-color Carbon Black). Neu offen: siehe
    UEBERGABE.md Abschnitt 3. Faktenbasis mit Quellen: `_handover/recherche/karte-anfahrt-faktenbasis.md`. Hausstil fuer
    Texte aus dessen Projektanweisungen in CLAUDE.md uebernommen. Status: erledigt
66. [Kunde 18.10.] Gross- und Kleinschreibung: alle Versalien (26 Regeln `text-transform: uppercase` in styles.css) auf
    allen fuenf Seiten durch normale Schreibung ersetzt, DE nach deutschen, EN nach englischen Regeln (Satzanfang gross,
    "Start project", "Send an e-mail"); Abkuerzungen (AG, FEM, CFD, EFZ, DE/EN) bleiben gross, info@iro.swiss klein.
    Laufweite `--tracking-nav` -.01em statt -.03em, fruehere 12-px-Labels auf .875rem. ZU-1: Zeile ueber der Unternehmen-
    Headline "IdeeRoth AG · Swiss" (beide Sprachen). SP-1: Sprachwahl Kuerzel DE/EN gross, Sprachnamen normal.
    Anfuehrungszeichen «» auch in Datenschutz und Consent-Text. Status: erledigt in r1
67. [Kunde 18.10.] Hero: Titel ein Satz "Von der ersten Idee / bis zur Serie." / "From the first idea / to series
    production."; Intro bleibt (HI-4), nur EN geglaettet ("through to series development"). Zweiter Button CT-2 "Fuenf
    Schritte" / "Five steps". Kennzahlen: "20+ Jahre / Erfahrung" bleibt (Wert vom Kunden noch zu bestaetigen),
    HK-1 "1 Adresse / von Skizze bis Prototyp" (EN "1 partner / from sketch to prototype", zaehlt nicht hoch), dritte
    Kennzahl nach Diktat "130 dB / lacht der Chef, wenn der Zwanziger faellt" (EN "the boss's laugh when it clicks"),
    Idee nach dem Vorbild Ing. Raimund Brandauer GmbH, Wortlaut eigen. Status: erledigt in r1
68. [Kunde 18.10.] Unternehmen: Leitsatz LS-3 "Der Erfolg eines Produkts steckt in seiner Einfachheit. Darum heisst
    «Aus weniger mehr entwickeln» fuer uns: weniger Teile, weniger Komplexitaet, weniger Aufwand bis zur Serie. Was ein
    Produkt nicht braucht, lassen wir weg." Headline mit Punkt (Hausstil). Steckbrief weggelassen (SB-1). Status: erledigt in r1
69. [Kunde 18.10.] Kompetenzen: Ideation-Kurzzeile KZ-2 "Ideen auf das Wesentliche bringen."; Simulation-Karte
    Grammatik ("und CFD, wie ...", "bleiben wir bei Methoden und Validierung auf dem aktuellen Stand"). Status: erledigt in r1
70. [Kunde 18.10.] Leistungen: Kicker TI-1 "In fuenf Schritten zur Serie" / "Five steps to series production"; Schritt-
    texte LT-1 (01, 03, 04, 05 neu); Ergebniszeile ER-1 unter dem Schritttext ("Ergebnis" / "Deliverable", blendet nach
    den Woertern ein, `.pstep__out` in der Quelle, `.process__out` in der Caption). Damit die Caption nicht ueberlaeuft:
    Prozess unter 640 px 53rem, 640-767 64rem, 768-1023 58rem hoch, ab 1024 min-height 56rem und Caption hoechstens
    bis 100 % - 12rem; data-capw 28/24/24/26/24rem. Gemessen 320 bis 2560 px DE/EN ohne Ueberlauf. Status: erledigt in r1
71. [Kunde 18.10.] Team-Zeile 05 Diskretion (D-1, Ort O-1): "Ihr Produkt traegt Ihren Namen." Text D-1 unveraendert,
    der erste Satz als Text, die beiden kurzen Saetze als Punkte rechts (sonst stand die Zeile zehnzeilig neben einer
    leeren Spalte). Status: erledigt in r1
72. [Kunde 18.10.] Team-Zeile 06 Branchen (BR-3 mit Branchen aus dem Diktat): "Vom Start-up bis zum
    Industrieunternehmen." / "Wir arbeiten ueberall, wo Teile in Serie entstehen." Liste: Werkzeugbau; Kunststoffspritz-
    guss, Druckguss und Blechbearbeitung; Maschinen- und Anlagenbau, etwa fuer die Abfuellung; Maschinen fuer die
    Lebensmittelverarbeitung in Haushalt, Gastronomie und Industrie; Pharma und Medizinaltechnik. Aus Diskretion bewusst
    weggelassen (Rueckschluss auf einzelne Kunden moeglich): Schwerindustrie/Stahlseile, Druckgussmaschinen, einzelne
    Lebensmittel, Medikamentenverpackungen, Diebstahlsicherungen. Form nach Vergleich mit 21 Anbietern (8 CH, 13 DE/AT):
    Textliste ohne Namen, Logos oder Unterseite. Status: erledigt in r1
73. [Kunde 18.10.] Team-Zeile 07 Zusammenarbeit "So beginnt ein Projekt.": Erstgespraech bei Ihnen oder bei uns,
    Geheimhaltungsvereinbarung auf Wunsch, ausfuehrliche Klaerung, danach Offerte mit Aufwand und Terminen und feste
    Ansprechperson (W, ohne Video). Dazu XS-1 wortgetreu und Kleinserien nach Diktat: mit der Schwesterfirma ohne Namen,
    Teile ueber die IdeeRoth AG, eine einzige Ansprechperson, auch fuer die Serie (Diktat ersetzt Klick SY-3).
    Abweichung: XS-1 und Kleinserien stehen in Zeile 07 statt unter den fuenf Schritten, dort waere nur mit einem neuen
    Element Platz. Team-Zeilen: Einblend-Staffel ab Zeile 04 gedeckelt (sonst 1.5 s Wartezeit bei Zeile 07).
    Cache-Version 20261018b. Status: erledigt in r1
74. [Kunde 19.11.] Fotos mit erfundenen Personen: alle Bearbeitungen auf Plausibilitaet pruefen (Teint, Haarton,
    Arme und Haende passend zum Gesicht), der Lehrling passte nicht. Umgesetzt: 18 Master in Originalgroesse aus den
    unveraenderten Originalfotos neu aufgebaut, Lehrling neu und auf sechs Fotos dieselbe Person, Haende des zweiten
    Mannes an das Gesicht angeglichen, Farben wie im Original (kein Farbstich mehr). Die Mitarbeiterin bleibt auf
    allen Fotos original (Kundenkorrektur 19.11.). Zehn Fotos im Fundus von r1 ersetzt (09, 10, 11, 12, 15, 16, 18, 19,
    20, 21, je mit Mobilvariante), Bildausschnitt unveraendert, kein Eingriff in HTML, CSS oder JS, Cache-Version
    bleibt. Sweep 60/60 ohne Befund. Verfahren und Pruefung: `_handover/tools/fotomaster/README.md`.
    Status: erledigt in r1. Offen (Entscheid Kunde): fuenf uebernommene Koepfe gleichen im Gesichtsvergleich noch der
    echten Person, davon drei auf der Seite (16 rechts, 21, 11); Fotos der PowerPoint-Vorlage und der Fundus im Root
    zeigen noch den alten Stand.
75. [Kunde 19.11.] Mobilvarianten der Fotos (`NN-m.webp`) sind ausser im Ladepanel nirgends eingebunden, alle Geraete
    laden die grosse Datei. Vorgemerkt fuer das naechste Ueberarbeiten der Seite (picture oder srcset).
    Status: offen (vorgemerkt, siehe UEBERGABE.md)
76. [Kunde 20.11.] Entscheide zu den offenen Punkten aus 74: (1) Die drei Koepfe auf der Seite, die der echten Person
    noch glichen (16 rechts, 21, 11), neu erzeugen, aber als zusaetzliche Bilder: Fundus 24, 25, 26 (Gesichtsvergleich
    0.11, 0.16, 0.22 statt 0.62, 0.44, 0.43; gleiche Person ab 0.363), die Seiten zeigen weiter 16, 21, 11.
    (2) Uneinheitliche Figuren so belassen. (3) PowerPoint-Fotos aktualisieren: Beispieldecks aus den Mastern, dabei
    alle Fotos zugeschnitten statt gestaucht (Fehler seit 15.10.) und auf der Folie "Ihre Ansprechpersonen" Foto 14
    (Inhaber) statt einer erfundenen Person (Kundenwunsch). (4) Die Taetowierung am Knoechel darf sichtbar bleiben.
    Master-Paket `IRo_Fotomaster_2026-11-20.zip` (21 Master) im Higgsfield-Konto.
    Status: erledigt. Kundenentscheid 20.11. nach Vergleich (`r1/vorschau-fotos.html`): alle Fotos bleiben, wie sie
    sind; die Seite zeigt weiter 16, 21, 11, die Fassungen 24, 25, 26 bleiben als Reserve im Fundus.
77. [Kunde 20.11.] Foto 01 (Espressobezug an der Kaffeemaschine) ist veraltet, das Geraet gibt es nicht mehr: nirgends
    mehr verwenden. Umgesetzt: In der Rotation Unternehmen (Position 1 von 10) steht 08 (Glasfront und Terrasse) statt
    01, ebenso auf den Vorschauseiten Layouts und Uebergaenge. Der eingefrorene Root (Stand 30.09.) zeigt 01 weiter
    (Vergleichsbasis, nicht anfassen). Hinweis: Die Kaffeebar an der gruenen Wand ist klein im Hintergrund von 06
    (Rotation) und 23 (frei) zu sehen. Status: erledigt in r1
78. [Kunde 20.11.] Foto 12 aus der Rotation nehmen und nirgends verwenden. Umgesetzt: Position 5 der Rotation zeigt 27
    (Team am langen Tisch mit der Mitarbeiterin, neu im Fundus aus Master x6; das Foto fehlte in der Bilduebersicht).
    Status: erledigt in r1
79. [Kunde 20.11.] Prozess "In fuenf Schritten zur Serie": Bildwechsel wie Vorschau Uebergaenge 04 Clear, Tempo 1, Takt
    3 s nur ohne Mausbedienung; das Schwenken und Kippen der Buehne entfaellt. Status: erledigt in r1 (Cache 20261120).
    Kundenentscheid 20.11.: 04 Entwicklung bleibt 21, 05 Prototyp bekommt 22 (3D-Drucker mit Mustern), sobald das alte
    Logo auf den Mustern ersetzt ist (Kunde liefert das Bild). Foto 06 bleibt in der Rotation (alte Kaffeemaschine nur
    klein im Hintergrund). Kunde lieferte 22 mit neuem Logo (2000 x 1333, gleicher Ausschnitt), 22.webp und 22-m.webp neu,
    05 Prototyp zeigt 22. Status: erledigt in r1
80. [Kunde 20.11.] Texte: Ideation-Karte (Pruefung vor der Detailkonstruktion mit Skizzen, 3D-Entwuerfen und
    Kostenschaetzung), Simulation-Karte (NAFEMS-Satz: Mitgliedschaft haelt uns auf dem aktuellen Stand), Schritte 01 Idee
    (Kundentext), 02 Konstruktion (Kundentext: "Mit moderner CAD-Software ... Basis fuer Simulation und fuer erste Prototypen"), 04 Entwicklung (senkt das Risiko teurer
    Aenderungen beim Serienanlauf), 05 Prototyp (Zulieferer, die in ihrer Disziplin zu den besten gehoeren: CNC-Fraesen und
    -Drehen, additive Fertigung, Schweissen, Giessen), Team-Einleitung (Fachleute fuer Konstruktion, Simulation und
    Prototypenbau). Je DE und EN, Karten und Captions in allen Breiten ohne Ueberlauf. Status: erledigt in r1
81. [Kunde 20.11.] Branchen: "Maschinen- und Anlagenbau, etwa fuer die Abfuellung von Fluessigkeiten und Feststoffen".
    Danach Pruefung der englischen Fassung aller fuenf Seiten (393 Textpaare): Korrekturen u. a. Team-Titel, Leitbild,
    Branchen, Karriere (Titel, Initiativbewerbung, Konstrukteur/-in EFZ einheitlich), Kontakt, Impressum ("Liability for
    links"), Datenschutz (Rechte, Aenderungen, Karte). Neu zweisprachig: Alt-Texte aller Fotos (data-en-alt, main.js
    applyLang), aria-Labels Hauptnavigation, Kennzahlen, Kompetenzen, Leistungen, "Google opt-out add-on". Cache
    20261120b. Status: erledigt in r1
82. [Kunde 20.11.] Ladepanel zum Vergleich ohne Fotos, nur das IRo-Zeichen fuellt sich von unten nach oben ("vielleicht
    ist weniger mehr"). Umgesetzt als Variante: r1/?lade=logo; ohne Parameter bleibt das Panel mit Fotokarten. Dauer
    3,3 bis 3,5 s statt 4,4 s. Kundenentscheid 20.11.: "nur Logo" wirkt cleaner, ist Standard (data-preloader="logo");
    das alte Panel bleibt unter r1/?lade=fotos erreichbar. Cache 20261120d. Status: erledigt in r1
83. [Kunde 20.11.] Mobile Version "passt noch gar nicht", Vorbild die Mobilansicht der Vorlage. Unter 768 px jetzt wie
    dort: Hero mit Titel oben, Foto 358/448 mit Kennzahlen, Intro, Linie, Buttons; Mission zentriert; Prozess mit dem
    aktiven Schritt ueber dem Foto, Leiste 01-05 direkt darunter, Text und Ergebnis darunter; Kontakt zuerst Foto mit
    Aufruf, dann schwarze Spalte mit Links und Adresse. Tablet und Desktop unveraendert. Geprueft 320 bis 767 px in DE
    und EN, Sweep ohne Befund. Cache 20261120e. Status: ersetzt durch 84
84. [Kunde 20.11.] Hochformat "mehr wie die Desktop-Version" (Handy quer passte schon): Hero vollflaechig mit Titel
    links oben, Linie, Intro links, Kennzahlen rechts (Unterzeile gedaempft), Schlusszeile rechts, Buttons; Unternehmen
    mit Themenliste neben dem Foto; Prozess mit grossen Schrittzeilen um das Foto; Kontakt mit Aufruf, Buttons,
    Rechtszeile und Copyright im Foto wie am Desktop. Header: Eckpunkte der Menue-Zelle waren zu einem Strich verzogen,
    der Punkt unten fehlte (Selektor `.hdr__burger i` traf auch die Punkte), behoben auf allen Seiten. Geprueft 320 bis
    767 px in DE und EN, Sweep ohne Befund. Cache 20261120f. Status: erledigt in r1
85. [Kunde 20.11.] Beim Anscrollen des Startbilds auf dem Handy "sehr unruhig": Die scroll-gekoppelten Federn (Startsektion
    rutscht und blendet aus, Foto-Parallaxe) hingen dem nativen Scrollen hinterher. Auf Touch-Geraeten abgeschaltet,
    Header-Farbe schlanker nachgefuehrt. Handy quer: Header kompakter (3rem) und beim Runterscrollen ausgeblendet, beim
    Hochscrollen sofort zurueck; der Scrollbalken des Systems laesst sich nicht verschieben, laeuft so aber beim
    Runterscrollen nicht mehr ueber den Header. Cache 20261120g. Status: erledigt in r1
86. [Kunde 20.11.] Go-Live vorbereiten mit Endkontrolle, ohne externe Dienste ausser Google, Seite soll wie selbst
    entwickelt wirken. Entscheide: Karte auf der Kontaktseite durch Button «Route in Google Maps» ersetzt, Routenlinks
    (Apple, SBB, Faehre) und Badge-Links bleiben, «20+ Jahre» stimmt. Umgesetzt: Lenis durch eigenes SmoothScroll
    ersetzt, toter Link berufsbildungplus.ch durch karriere.html#lehrstelle ersetzt, 404-Seite, neue .htaccess,
    Social-Media-Bild og.jpg, Datenschutz an das tatsaechliche Verhalten angepasst (keine Karte, Sprachwahl im
    localStorage, GA4 ohne IP-Speicherung, Widerruf loescht _ga-Cookies), Kontraste der Labels, Esc schliesst das Menue,
    Build-Skript mit ZIP. Cache 20261120i. Status: erledigt, Paket _release/iro-swiss-www-20261120.zip
    Nachtrag: Der Kunde hat das Paket am 20.11.2026 hochgeladen, v2 ist live. Eingefroren als Branch golive-2026-11-20
    (Commit 72a3797).
87. [Kunde 21.11.] Handy hochkant: Die durchscheinende Sonne im Startbild soll beim Titel «Aus weniger mehr entwickeln.»
    stehen. Foto so verschoben, dass die Sonne knapp unter der Kopfzeile neben dem Titel liegt (Rechnung in CLAUDE.md),
    Schleier oben leichter. Geprueft 320 bis 430 px. Cache 20261121a. Status: erledigt in r1
88. [Kunde 21.11.] Handy quer und Tablet sollen wie Desktop aussehen (Text im Foto), universell fuer alle Geraete; Master
    bleibt die Laptop-Version. Eigener Block 768 bis 1023 px und Handy quer: Startbild vollflaechig mit Titel, Linie,
    Intro, Kennzahlen, Schlusszeile und Knoepfen im Foto, Sonne beim Titel, Unternehmen mit Themenliste und Mission
    neben dem Foto; bei geringer Hoehe kompakter (Knoepfe neben der Schlusszeile). Desktop ab 1024 px unveraendert.
    Geprueft 667 x 375 bis 1023 x 768 und 768 bis 1180 hochkant. Status: erledigt in r1
89. [Kunde 21.11.] Kontaktseite: Apple Karten gestrichen (Routenplanung nur Google Maps, dazu SBB- und Faehrfahrplan),
    alles zu Schranke und Baustelle entfernt (keine aktuellen Verkehrsinformationen, Texte sollen zwei Jahre gelten),
    Anreise in Aufzaehlungen mit Zwischentiteln und rund 40 % kuerzer, Satz zu Treppenhaus, Hochparterre und
    Anlieferung bleibt. Datenschutz ohne Apple, Abschnitte neu nummeriert. DE und EN. Status: erledigt in r1
90. [Kunde 21.11.] Keine Strichpunkte, nirgends (Komma oder kurze Saetze). Auf allen Seiten in DE und EN ersetzt, neue
    Regel in CLAUDE.md. Status: erledigt in r1
91. [Kunde 21.11.] Neuer Knopf im Startbild vor «Kompetenzen entdecken» und «Fuenf Schritte»: «Offene Lehrstelle»
    (EN «Open apprenticeship»), fuehrt zu karriere.html#lehrstelle, leicht zu aendern (eine Zeile in index.html).
    Bewegung waehlbar: A Puls (gruener Punkt sendet Ringe, eingestellt), B Atem (Flaeche atmet gruen), C Glanz
    (Lichtstreif); Vorschau r1/vorschau-aktuell.html. Bei reduzierter Bewegung steht alles still. Status: erledigt in r1,
    Wahl der Bewegung offen
92. [Kunde 21.11.] Archiv fuer Marketing mit allen Texten DE/EN (getrennt), Bildern, Stil- und Wording-Regeln, fuer
    Menschen und KI lesbar: _release/iro-website-archiv-20261121.zip (_handover/tools/archiv/build_archiv.py). Neues
    Upload-Paket _release/iro-swiss-www-20261121.zip. Status: erledigt
93. [Kunde 21.11.] Aktuell-Knopf: Variante C Glanz (data-attn="glanz"). Knopf bleibt, bis der Kunde meldet, dass die
    Lehrstelle besetzt ist. «Initiativbewerbung» duzt weiter (kein Wechsel auf «Sie»). Status: erledigt in r1
94. [Kunde 21.11.] Impressum und Datenschutz mit Better Call Claude pruefen: Datenschutz ergaenzt (Stand-Datum, Rechte,
    EDOEB, Auslandsbekanntgabe Google, Aufbewahrung, IP-Adresse ohne Zusage zur Kuerzung), Impressum Haftung «soweit das
    Gesetz dies zulaesst». Offene Punkte in _handover/recherche/rechtspruefung-impressum-datenschutz-2026-11-21.md.
    Status: erledigt in r1, offene Punkte beim Kunden
95. [Kunde 21.11.] Schritt-fuer-Schritt-Anleitung fuer die Google Search Console: _release/ANLEITUNG-SEARCH-CONSOLE.md.
    Paket _release/iro-swiss-www-20261121b.zip, Archiv _release/iro-website-archiv-20261121b.zip. Status: erledigt
96. [Kunde 21.11.] Angaben zur Rechtspruefung: UID CHE-407.745.534 ins Impressum, Google Analytics bewahrt 14 Monate
    auf, Hinweis zu KI-Fotos nur im Impressum («Ein Teil der Fotos auf dieser Website wurde mit KI bearbeitet.»),
    Server-Logfiles liegen bei Hostpoint, den Rest regelt Hostpoint. DE und EN. Paket _release/iro-swiss-www-20261121c.zip,
    Archiv _release/iro-website-archiv-20261121c.zip. Status: erledigt
97. [Kunde 21.11.] Paket 20261121c ist die freigegebene Version: auf GitHub eingefroren als Branch freigabe-2026-11-21.
    Status: erledigt
98. [Kunde 14.12.] Neues IRo-Designsystem aus dem Layout der Website: Unterlagen im Ordner `designsystem/` (Farben,
    Schrift, Raster, Komponenten, Bewegung, Logos, Entscheide, tokens.json). Form F-3: das Repository ist die Quelle,
    das Artifact «Design System» die Ansicht. Umfang U-2 (Kunde 14.12.): das System deckt alles ab (Web, Office, Druck,
    Video), Word-, PowerPoint- und uebrige Office-Vorlagen werden aber erst separat angepasst. Office-CD C-1 (Kunde 14.12.): das neue System
    (Inter, Signal Green #25C77A) ersetzt das alte Office-CD (Century Gothic, #00B51A), Vorlagen folgen separat.
    Status: in Arbeit (Artifact)

### Bewusst anders (kein Handlungsbedarf, nur bestaetigen)
- Prozentzahl in Signal Green statt gedaempftem Weiss. Fuellfarbe der Buttons Signal Green statt Weiss.
- Teamfoto plus Werte-Zeilen statt Portraits; keine Kontakt-Formularkarte; Badges in der Schiene.
- Fresh-Mint-Zeilen statt #ebebeb (Kundenfarben), Carbon Black / Ice Mint statt Schwarz / #f5f5f5.

## Teil 2 - Fuer den menschlichen Betrachter (Vorschau, Details beim Durchgehen)
1. Ladephase insgesamt kuerzen (Punkte 1 bis 4) und fuer Wiederbesucher im selben Besuch ueberspringen (sessionStorage).
2. Hero: Schleier fuer das helle Gegenlicht-Foto verstaerken (identisch auf Finale-Karte), Labels und CTA-Rahmen heller,
   oder Foto-Ausschnitt verschieben, damit der Sonnenstern nicht unter der Headline liegt.
3. Hero: Eyebrow "IdeeRoth AG · Produktentwicklung aus der Schweiz" ueber der Headline, damit in 10 s klar ist, was wir tun;
   Intro kuerzen (sagt heute dreimal dasselbe).
4. Kennzahlen: echte Werte oder Zeile streichen; "5 Leistungen" nie hochzaehlen.
5. Unternehmen: Fotowechsel 520 ms -> 1000 ms, weichere Ueberblendung; Reihenfolge nach Themen (zwei Fotos je Thema);
   Doppelungen 10 und 15 aufloesen, Foto 08 nutzen, Simulations-Foto beim Kunden anfordern.
6. Prozess: inaktive Schritte lesbar (Opazitaet 0.3 -> 0.5, Blur 5 -> 1.5 px), Auto-Weiterschalten auch auf Desktop,
   erst bei echtem Anfahren eines Schritts stoppen; breitere Schrittnamen; mobil tappbare 01-05-Leiste.
7. Kompetenzen -> Leistungen verbinden: Karten nach den Prozessschritten benennen und auf den passenden Schritt springen.
8. Team: Blur 14 -> 6 px, schnellere Feder, Fliesstext nur einmal animieren (mode once); Slogan nicht sechsmal.
9. Kontakt: eine solide Primaeraktion (E-Mail gruen), Scrim, lesbare Rechtszeile.
10. Mobil und Barrierefreiheit: <picture> mit -m-Fotos (1.5 MB weniger), Fokusring auf hellem Boden dunkel,
    aria-live nur bei Nutzeraktion, Navigation in Seitenreihenfolge, Versal-Labels bei 12 px mit positiver Laufweite.

## Runde 1 (Ordner `r1/`, Stand 08.10.2026) - Kundenwuensche vom 08.10.
Vorschau: https://iro101101.github.io/IRo-landingpage/r1/ (Root bleibt der Stand vom 30.09. zum Vergleich).
Umgesetzt in r1:
- Ladepanel: Hochzaehlen bis 100 % doppelt so lang (1.9 s statt 1.0 s), Panel insgesamt ca. 4.3 s.
- Bodenwechsel ab 768 px doppelt so lang (90 % in 1.2 s statt 0.55 s), beide Richtungen gleich. Unter 768 px folgt
  der Boden dem Scrollweg (kein Text mehr in der eigenen Bodenfarbe, Befund 2 des Handy-Audits).
- Prozess: Hintergrundzeilen 30 % groesser, Foto 15 % kleiner, Unschaerfe 2.5 statt 5 px, Deckkraft .45 statt .3.
- Mobil (unter 768 px, Audit mit 142 Rohbefunden): Prozess gestapelt mit Leiste 01-05 (Punkt 38), Abstaende im
  Unternehmen-Block (Punkt 37), Header deckend in Bodenfarbe (auch Tablet), Root-Schrift mit Untergrenze 14 px,
  keine Schrift unter 12 px, Tap-Ziele 40 px, Kontakt-Parallaxe ohne Ueberdeckung der Adresse, Hero-CTAs ueber der
  Falz (390 px), Datenschutz-Titel nicht mehr abgeschnitten, Rechtszeile ohne haengenden Trennstrich, Navigation
  768 bis 1023 px ohne Ueberlappung (Punkte 9 und 40), Sprachpanel-Klick, Unterseiten-Links ohne Unterstreichung.
- Pruefung r1: Sweep 48/48 (4 Seiten x 6 Viewports x DE/EN) ohne Overflow, Konsolenfehler, Ladepanel-Haenger;
  zwei unabhaengige Audit-Runden auf 390/360/320/768/1024 plus Unterseiten.
Entschieden am 09.10.2026 (Vorschauseiten bleiben in r1 als Nachschlagewerk):
- Fotowechsel Unternehmen (zweiter Entscheid am selben Tag): 04 Clear im Takt 2 s mit 40 % schnellerer Feder
  (`data-transition="clear" data-interval="2000" data-speed="1.4"` am Rahmen; Feder 55/22 wird zu 107.8/30.8, unscharf
  zu scharf: 90 % nach 0.62 s statt 0.87 s). Alle sieben Uebergaenge aus `vorschau-uebergaenge.html` liegen als
  Bibliothek TRANSITIONS in main.js (dissolve, dissolve-settle, wipe, clear, deal, turn, push), waehlbar per
  data-transition, Takt per data-interval, Tempo per data-speed an jedem Fotostapel; die anderen Bloecke bleiben wie bisher.
- Unternehmen U-A: Themenliste links und Mission rechts neben dem Foto, beide an der Rahmenunterkante, Mission ohne
  Einzug (Punkt 19 erledigt). Karten K-A: alle vier gleich hoch (30rem, xl 34rem; Punkt 21 erledigt). Team T-A
  (zweiter Entscheid): Zeilen auf 64rem begrenzt und zentriert, Spaltenbreiten wie in der Vorlage.
Nicht in r1 (bewusst, Kunde): Hero-Text (spaeter), Karten bleiben vier, Teil-1-Punkte 4, 7, 8, 11, 15.
