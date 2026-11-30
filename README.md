# 🌦️ Trocken-Fenster

**Tür 1** im App-Adventskalender [24times26](https://github.com/24times26/mng-overview) · Dienstag, 1. Dezember 2026 · Lifehelp

> Zeigt minutengenau, wann es auf deinem Weg trocken bleibt.

## MVP / PoC

- [x] Standort per Geolocation, Fallback: Ort suchen (Open-Meteo Geocoding)
- [x] Open-Meteo `minutely_15` Niederschlag für die nächsten 2 h
- [x] Balken in 15-Min-Schritten
- [x] Klartext: «Jetzt trocken bis 16:30» oder «Trocken ab 17:15 für 40 Min»
- [x] Schwelle für «trocken» einstellbar (Standard < 0.1 mm)

**Fertig, wenn** Beim Öffnen ist innert 3 s klar, ob und wann es trocken ist.

## Optionale Ziel-Funktionen

- [x] Ortssuche weltweit: Länder-Dropdown für PLZ (zippopotam.us) neben Open-Meteo Geocoding
- [x] Radar-Karte: letzte ~2 h (RainViewer, gratis bis Zoom 7) auf einer Grundkarte
- [x] Sonne in der Nähe (v2): Raster von 3–72 km plus benannte **Gipfel und Aussichtspunkte** aus OpenStreetMap (Overpass, bis 40 km), Open-Meteo-15-Min-Sonnenscheindauer. Bewertet wird die Sonne **bei deiner Ankunft** (geschätzte Fahrzeit) für 90 Min. Eine **Nebelobergrenze** wird aus dem Höhenprofil (Feuchte der Druckflächen 1000–700 hPa) geschätzt: Gipfel darüber gelten als sonnig, auch wenn das Modell den Hochnebel zu grob auflöst (z. B. Uto Kulm von Friesenberg aus). Glättung gegen Ausreisser, gewählt wird der **nächste** sonnige Ort (Gipfel bevorzugt), dazu Alternativen. Scheint die Sonne schon, heisst es «Hier und jetzt». Abends wird für morgen früh gesucht. Karte mit allen geprüften Punkten, Routenlink
- [x] Tabs Trocken / Sonne / Radar (merkt sich den letzten Tab, Link mit `#sonne` oder `#radar`)
- [x] Temperatur jetzt (und gefühlt) oben rechts, beim Sonnenziel die Temperatur dort (bei Inversion oft wärmer)
- [x] Zoombare Karten (ziehen, zwei Finger, Mausrad, +/−), Punktgrösse = Sonnenminuten, Tippen zeigt Details
- [x] «Mehr Sonne»: hat das Ziel (auch dein Ort) nicht volle Sonne, wird ein Ort mit deutlich mehr Sonne vorgeschlagen
- [x] «Hier und jetzt»: Sonnenstreifen unter den Balken und Hinweis, ob und bis wann am Standort die Sonne scheint
- [ ] Weg-Modus: Start und Dauer eingeben → «passt» / «nimm den Schirm»
- [ ] Gespeicherte Orte (Zuhause, Büro, Schule)
- [ ] Schnee und Eisregen unterscheiden
- [ ] Als PWA installierbar, Startbildschirm-Icon

## Rahmen

- Eine einzelne `index.html`, kein Build-Schritt, läuft im Handy-Browser
- Daten nur lokal (localStorage oder URL), kein Login, kein eigener Server
- Max. 2h aktives Prompting · geschätzt 1h
- Technik: api · Risiko: 15-Min-Prognose nicht überall gut
- Ähnlichster bekannter Titel: 70% Apple Wetter (Minuten-Niederschlag, ehem. Dark Sky)

## Bauen

Den Inhalt von [`PROMPT.md`](PROMPT.md) in Claude, ChatGPT oder ein anderes Modell geben und das Ergebnis als `index.html` speichern.

## Log

- Modell(e): mistral-large-4-0 (via Vibe Code)
- Aktive Prompting-Zeit: 1 Session
- Von Hand korrigiert: nein
- Überarbeitung (Claude Opus 5.5): neues Design (hell/dunkel), Ortssuche als Sheet, Sonnen-Algorithmus v2, Zeitzonen-Fehler behoben (Balken «jetzt» zeigte die Prognose von in 1 h)
- Design von Tür 4 (Leave Now) übernommen: Zustandsfarbe über die ganze Fläche, Schrift Zuricc (SIL OFL, `fonts/`), Countdown bis Regen bzw. trocken, Wettersymbol neben der Temperatur, Reiter unten
- Testen ohne Standort: `?demo`

## Grundkarte und API-Key

Ohne Key zeigt die Karte OpenStreetMap-Kacheln. Für die ruhigere CARTO-Karte (hell/dunkel):

1. Kostenlosen Key holen: https://carto.com/basemaps/apikey (kein Konto nötig)
2. Key auf die Website `24times26.github.io` beschränken
3. In `index.html` bei `CARTO_KEY_DEFAULT` eintragen, oder zum Testen die App einmal mit `?cartokey=DEIN_KEY` öffnen (wird auf dem Gerät gespeichert, `?cartokey=` löscht ihn)
- Bester Prompt: `PROMPT.md` unverändert
- Link: https://24times26.github.io/01-trocken-fenster/
