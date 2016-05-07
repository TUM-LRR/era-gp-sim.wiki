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

## 07.05.2016 - 13:00 bis 14:00 Uhr

**Anwesend:** [@ProfPille](https://github.com/ProfPille), [@janschopohl](https://github.com/janschopohl), [@TobiasHoll](https://github.com/TobiasHoll), [@erik.pohle](https://github.com/ErikP0), [@yuriy_arabskyy](https://github.com/yuriyarabskyy), [@0xdelta](https://github.com/0xdelta)

Google Hangout um Architektur und Core Team auf den gleichen Stand zu bringen.

- Speicher mit variable Zellengröße für unterschiedliche Architekturen (über ein Template)
- Verwendung "normaler" C++ Basistypen für arithmetische Operationen in der Architektur wahrscheinlich für die meisten Architekturen ausreichend. Alternativ wird vom Core ein Datentyp für variable Bitlänge zur Verfügung gestellt
- Sowohl Core, als auch Architektur sind ein Objekt. Damit wird Unabhängigkeit zwischen den einzelnen Modulen sichergestellt.
- Im Konstruktor der Architektur werden die benötigten Datenstrukturen instantiiert (d.h. Register, Speicher, etc). Das Architekturobjekt ist also der "Eigentümer" von den Objekten (wie z.B. Register)
- Register sind ebenfalls Objekte. Diese Objekte enthalten den Wert des Registers sowie etwaige Meta Informationen wie z.B. Namen, Aliase, Zugehörigkeiten zu anderen Registern
- Core ist der Mittelpunkt der Anwendung. Er hat Zugriff auf alle anderen Module. Alle anderen Module haben jedoch nur Zugriff auf den Core.
- Es werden Threads für Core, GUI, Parser sowie die Ausführung benötigt. Die einzelnen Module bekommen davon allerdings nichts mit, da sich der Core um die Synchronisation kümmert.
- Die Architektur stellt eine "Gebe nächsten Befehl"-Funktion zur Verfügung.
- TODO fürs nächste Gesamttreffen am 10.5.16
 - Abstimmung der einzelnen Module für Multithreading (z.B. Dateizugriffe)
 - Mehrsprachige Hilfetexte / Dokumentation für die Architekturen
 - Speicherreservierungen mit GUI/Parser abklären
 - Kleines Mini-UI für die Kommandozeile zum Testen, falls GUI lange braucht
