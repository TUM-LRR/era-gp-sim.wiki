# Protokolle der Core-Gruppe

## 20.04.2016 - 10:00

**Anwesend:** [@ProfPille](https://github.com/ProfPille), [@janschopohl](https://github.com/janschopohl), [@TobiasHoll](https://github.com/TobiasHoll)

- Threading
  - Threading-Libraries (→ Besprechung mit Rest der Gruppe)
    - Boost (für unterbrechbare Threads, etc.)
    - [Asynchronous](https://github.com/henry-ch/asynchronous)
      - sonst manuell implementieren (Scheduler-Thread mit Queues, Fehlerbehandlung, etc.)
  - Trennung von GUI- und Worker-Threadpools
- Speicher
  - flexible Zellgröße
  - little / big endian
  - Einheitlicher Rückgabetyp für `get`, mit getrennten Konvertierungsmöglichkeiten
- Register
  - Anlegen durch Architektur
  - Register-Aliase durch Angeben von Unterteilungen
- Syntaxbaum (→ Parser- und Architektur-Team)
- Bigints und -floats
  - für 128-bit-Extensions
  - Zweierkomplement / IEEE-754
- Planung der Interfaces mit den einzelnen Gruppen (→ Treffen verabreden, oder bei Gesamttreffen)