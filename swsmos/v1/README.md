# swsmos/v1 — DWD-Straßenwetter-MOS (SWSMOS), gekürzt

Je Lauf eine Datei `<YYYY-MM-DD>/<HH>.json.gz`: nur die Stationen des GMA-Katalogs von buscosun, Spalten TL TS TD RC (TL/TS/TD in 0,1 °C, RC der Code wie geliefert), Vorlauf 1 … 48 h. Einmal geschrieben, nie neu.
`static/katalog.json`: der DWD-Katalog `swsKatalog.csv` (Streckentyp 1 freie Strecke / 2 Brücke, Belag 1 Asphalt / 2 Beton, Höhe), neu nur bei geänderter Prüfsumme.
Quelle: Deutscher Wetterdienst, opendata.dwd.de/weather/local_forecasts/swsmos, CC BY 4.0. Zweck: Baseline des virtuellen Fahrbahnsensors (buscosun-web audit/autobahnwetter.md §20).
