# depot-news – Regeln für Claude

Ablage der täglichen „Daily Portfolio News“ für die App „Depots“
(Repo `MtotheB/depot-news`, öffentlich). Aufbau von `news.json` steht in der
`README.md` und ist für die App verbindlich.

- Jeden Tag nur `news.json` und `news.html` überschreiben, direkt auf `main`
  committen und pushen (Commit-Nachricht: `News JJJJ-MM-TT`). Keine weiteren
  Dateien, keine Branches, keine Pull Requests.
- Das Repo ist öffentlich: keine Stückzahlen, Kaufkurse, Depotwerte, Namen,
  E-Mail-Adressen oder sonstige persönliche Daten, nur Nachrichten und Termine
  zu den Wertpapieren.
- `news.json` muss gültiges JSON nach Version 1 sein (vor dem Commit mit
  `python3 -m json.tool news.json` prüfen). Aufbau nur zusammen mit der App
  ändern und dann `v` anheben.
- `news.html`: alle Farben nur über CSS-Variablen in `:root` (`--leinen`,
  `--leinen-2`, `--tinte`, `--tinte-60`, `--linie` …); die App überschreibt sie im
  dunklen Design. Namen der Variablen nicht ändern.
