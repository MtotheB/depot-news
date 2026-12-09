# depot-news

Tägliche „Daily Portfolio News“ für die Android-App „Depots“. Die Dateien
schreibt die geplante Claude-Aufgabe „Daily Portfolio News (12 Uhr)“ jeden Tag
neu; die App liest `news.json` ohne Anmeldung über

    https://raw.githubusercontent.com/MtotheB/depot-news/main/news.json

Das Repo muss dafür **öffentlich** sein. Ältere Ausgaben stehen in der
Git-Historie.

## Dateien

- `news.json`: aktuelle Ausgabe für die App (Aufbau unten).
- `news.html`: dieselbe Ausgabe im Zeitungslayout (zum Lesen im Browser).

## Aufbau `news.json` (Version 1)

```json
{
  "v": 1,
  "datum": "2026-12-10",
  "erstellt": "2026-12-10T12:20:00+01:00",
  "zusammenfassung": "Zwei bis vier Sätze zum Tag.",
  "meldungen": [
    {
      "isin": "US0378331005",
      "name": "Apple",
      "titel": "Überschrift der Meldung",
      "text": "Kurzfassung in zwei bis vier Sätzen.",
      "quelle": "Name der Quelle",
      "url": "https://…",
      "zeit": "2026-12-10T09:15:00+01:00",
      "stimmung": "positiv"
    }
  ],
  "termine": [
    {
      "datum": "2026-12-11",
      "isin": "US0378331005",
      "name": "Apple",
      "ereignis": "Quartalszahlen"
    }
  ]
}
```

- `v`: Version des Aufbaus; nur bei inkompatiblen Änderungen anheben.
- `datum`: Tag der Ausgabe (ISO `JJJJ-MM-TT`), `erstellt`/`zeit`: ISO 8601 mit Zeitzone.
- `meldungen[].isin`: ISIN des Wertpapiers, damit die App die Meldung der
  Position zuordnet; leer (`""`) für allgemeine Markt-Meldungen.
- `stimmung`: `positiv`, `negativ` oder `neutral`.
- Reihenfolge der `meldungen` = Wichtigkeit: Die App zeigt die ersten drei
  über der Depotliste, die ganze Ausgabe (`news.html`) auf einer eigenen Seite.
- `url`, `zeit` und `isin` dürfen leer sein; alle anderen Felder sind Pflicht.
- Nur reiner Text, kein HTML in den Feldern.
