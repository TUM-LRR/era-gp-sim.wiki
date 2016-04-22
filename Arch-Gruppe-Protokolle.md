# Protokolle der Arch-Gruppe  
## Protokoll vom 21.04.2016
**Anwesend [goldsborough](https://github.com/goldsborough), [0xdelta](https://github.com/0xdelta), [ErikP0](https://github.com/ErikP0), [yuriyarabskyy](https://github.com/yuriyarabskyy)**

Abgrenzung der Aufgaben von Parser und Architektur

**Aufgaben vom Parser**
 * Sammelt Labels (Marken) und wandelt diese in Zeilenadressen um. Für dies wird der übliche Two-Pass Vorgang nötig sein. Auch fügt er Konstanten ein und berechnet arithmetische Ausdrücke, bei der beide Operanten Zahlen/Konstanten sind (z.B. 4*20, MONITOR_ADRESS+4, ...). In diesem Sinne kann der Parser schon einige Vorarbeit zur Vereinfachung der Ausdrücke leisten.
 * Prüft Befehlsausdruck auf syntaktische Richtigkeit (z.B. per Regex, auch mehrere Regex für verschiedene Arten von ADD: ADD r1, r2; ADD r1, [r2], usw). Regex könnte auch aus externer Datei eingelesen werden; Gibt Befehl zur genauen Validierung an Architektur weiter (siehe unten)
 * Übersetzt den Assembler-Dialekt in einen (abstrakten) Syntaxbaum mit Knoten bestimmten Typs, der unabhängig von Dialekt und Architektur ist

**Knotentypen**
 1. Befehl (kann Befehl ausführen)
Nachfolgende Typen werden alle rekursiv vom Befehlstypen mit getValue() aufgerufen
 2. Immediate (Speichert einen Zahlenwert, der als Immediate/Zahlenkonstante interpretiert wird)
 3. _inline_ Speicherzugriff (Wertet den Teilbaum unter sich aus und erhält dann eine Adresse, macht einen Speicherzugriff und gibt anschließend den Wert in dieser Zelle zurück)
 4. _inline_ Arithmetische Operation (Berechnet die Summe/das Produkt der Werte des unteren Teilbaums)
 5. Register (Speichert interne Register-ID/Name des Registers und gibt als Wert den Wert des Registers zurück) _hier evtl. auch Rückgabe der Register-ID/Name als z.B Zielregister des Befehls_
 6. (Label, Speichert die Zeilennummer des Labels _nötig? Schließlich ist die Nummer ein Immediate, der dann bei einem Branch/Jump-Befehl als Zeilennummer interpretiert wird; Syntaxprüfung übernimmt Parser seperat

**Aufgaben Architektur**
* Bei Start/Laden des Moduls: Registernamen/IDs an Parser, konfiguriert Speicher (Little/Big Endian, Zellengröße, usw) nach ISO der Architektur
* Validiert Ausdrücke durch entsprechende Regexes, hat also eine `validate` Funktion.
* Ausführung eines Syntaxbaums:
  * Befehlsknoten wird aufgerufen (Sollte immer Wurzel des Syntaxbaums sein). Dieser ruft die Werte seiner Kindknoten ab
  * Kindknoten rechnet seinen Wert aus (_braucht Core-Referenz, z.B. für Speicherzugriffe/Register_)
  * Befehlsknoten interpretiert die Rückgabewerte entsprechend des Opcodes, den er repräsentiert (z.B Wert1=Zielregister, Wert2=Summenoperand1, Wert2=Summenoperand2) und führt evtl. Speicherzugriff aus