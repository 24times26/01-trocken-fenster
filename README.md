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
- [x] Radar-Karte: letzte ~2 h + Nowcast (RainViewer, weltweit, inkl. MeteoSchweiz-Radar)
- [x] Nächster sonniger Ort: Raster um den Standort (8/20/40 km), Open-Meteo-Stundenwerte (Niederschlag + Wolken), Name via Nominatim, inkl. Karten-Links (Google Maps / OpenStreetMap / geo:-URI für die Default-Karten-App)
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
- Bester Prompt: `PROMPT.md` unverändert
- Link: https://24times26.github.io/01-trocken-fenster/
