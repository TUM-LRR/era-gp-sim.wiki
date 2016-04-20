# Protokolle der Parser-Gruppe

## 20.04.2016 – 10:00 Uhr

**Anwesend**: [kreudom](https://github.com/kreudom), [DXIS](https://github.com/DXIS)

* [Parser-Generatoren](https://en.wikipedia.org/wiki/Comparison_of_parser_generators),
vereinfacht eventuell Bauen von Parsern/Präprozessoren usw.
* Präprozessor, Makros: Evtl. Vorkompilieren nötig. Wie sollen wir damit umgehen? -> Besprechung in großer Runde
* Wahrscheinlich werden wir nur Regex für die grundlegende Struktur der Assemblerbefehle benötigen...
(Gerade für RISC-V wird nicht mehr notwendig sein) Probleme gibt es bei Präprozessor und konstanten Ausdrücken, die zu vereinfachen sind (-> kontextfreier Parser)
* Symboltabellen für Konstanten, Konstanten einsetzen
* Aufgabenbereiche des Parsers (nach aktuellem Stand):
    * Anwenden eines Präprozessors/Makroerweiterung (falls wir uns so entscheiden)
    * Aufteilen der Befehle nach der grundlegenden Struktur
    * Evtl. auswerten und Einsetzen von Teilen der Operanden/Konstanten
    * Übergabe der Befehle an Core
* Absprechen (in dieser Reihenfolge)
    1. mit Core für Parser-Schnittstelle, wie erhält der Parser die Befehle? (Zeilenweise (Problem bei Makros, Präprozessor) oder ganzer Text oder nur Veränderungen)
    2. mit Core und Architektur den Syntaxbaum und evtl. Datentypen (Syntaxbaum? Oder vorgefertigte Struktur? Bsp.: Base, Offset, Scale, Displacement explizit angeben), dialektunabhängige Mnemos (s. Beispiel unten)
    3. mit GUI für Syntax-Highlighting
* Operatorenrangfolgen festlegen (wie weit soll der Parse-Baum gehen?
Soll z.B. (x+y) schon als entspr. Syntaxteilbaum oder als (x+y) eingespeichert werden?
Andererseits müssen dann auch Core usw. (x+y) parsen... Also eher komplett aufschlüsseln)
* Wahrscheinlich: Trennung von Dialekt/Metaassembler und Assemblersprache (-> Architektur)
* Bei Dialekten: Eventuell Probleme, da im Grunde unterschiedliche Befehle möglich (Lösung möglich, wenn trotzdem Mnemos und Befehlsformat für Dialekt eindeutig (wovon wir hier mal ausgehen und gerne Gegenbeispiele sehen würden))
```
movb $0x12, %al ;AT&T
mov al, 0x12 ;Intel
;d.h. Befehl und Operandenreihenfolge variieren
```