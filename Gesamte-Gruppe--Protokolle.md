# Protokolle bei Treffen der gesamten Gruppe

## 14.04.16, 16:15 Uhr

**Anwesend**: [@goldsborough](https://github.com/goldsborough), [@0xdelta](https://github.com/0xdelta), [@yuriyarabskyy](https://github.com/yuriyarabskyy), [@ErikP0](https://github.com/ErikP0), [@DXIS](https://github.com/DXIS), [@kreudom](https://github.com/kreudom), [@TobiasHoll](https://github.com/TobiasHoll), [@ProfPille](https://github.com/ProfPille), [@janschopohl](https://github.com/janschopohl), [@sabrie28](https://github.com/sabrie28), [@FelixOpolka](https://github.com/FelixOpolka), [@ERA-Andi](https://github.com/ERA-Andi)

### Gruppenaufteilung

- Das "Arch"-Team, welches sich um die Implementierung architekturspezifischer Eigenschaften kümmert (primär RISC V).  
Mitglieder: [@goldsborough](https://github.com/goldsborough), [@0xdelta](https://github.com/0xdelta), [@yuriyarabskyy](https://github.com/yuriyarabskyy), [@ErikP0](https://github.com/ErikP0)

- Das "Parser"-Team, das für das parsen der Eingabe zuständig ist.  
Mitglieder: [@DXIS](https://github.com/DXIS), [@kreudom](https://github.com/kreudom)

- Das "Core"-Team, das die Grundfunktionalität des Interpreters implementiert.  
Mitglieder: [@TobiasHoll](https://github.com/TobiasHoll), [@ProfPille](https://github.com/ProfPille), [@janschopohl](https://github.com/janschopohl)

- Das "GUI"-Team, das für die Oberfläche und die Nutzerinteraktion zuständig ist.  
Mitglieder: [@sabrie28](https://github.com/sabrie28), [@FelixOpolka](https://github.com/FelixOpolka), [@janschopohl](https://github.com/janschopohl), [@ERA-Andi](https://github.com/ERA-Andi)

> TODO: Sollen hier auch die echten Namen stehen?


### Funktionsweise des Interpreters

Außerdem haben wir uns erste Gedanken über den grundsätzlichen Aufbau und das Zusammenspiel der einzelnen Komponenten gemacht. Dabei wurden verschiedene Herangehensweisen diskutiert, aber wir haben uns auf folgendes Konzept geeinigt. Genauere Erklärungen und eine erweiterte Ausarbeitung folgen dann in einigen Wochen:

 - Der **Core** enthält alle aktuellen Daten in abstrakter Form, die aber von der Architektur entsprechend aufgelöst werden können. Außerdem gibt er die vom Parser erhaltenen Informationen an die jeweilige Architektur weiter und verändert entsprechend die abstrakten Daten.
 - Die **Architektur** enhält Informationen über den Aufbau der ISA und implementiert die konkreten Funktionen. Desweiteren sind dort die Dokumentation, Fehler und eventuelle Hilfestellungen und Hinweise für den Programmierer hinterlegt. Momentan planen wir, jede Architektur eine eigene C++-Bibliothek zu behandeln.
 - Der **Parser** analysiert den Assemblertext lexikalisch und syntaktisch (d.h. hier werden auch die verschiedenen Assemblerdialekte abstrahiert) und stellt die abstrakte Darstellungsweise dem Core zur Verfügung.
 - Die **GUI** passt sich entsprechend der Informationen aus der Architektur an und bietet Möglichkeiten zur Visualisierung der Programmausgabe an.

> TODO: stimmt das alles so? Kann vielleicht einer aus dem jeweiligen Team noch ein paar Sachen schreiben, wenn demjenigen noch was einfällt.


#Tagesordnung nächstes Treffen

**Donnerstag 28.04.2016, 14:00 MEZ**

**vor dem gewohnten Raum (01.08.011)**

1. Bericht der Teams

    a. Arch

    b. (B)Parser

    c. Core

    d. Gui

    e. Zeit für Diskussionen

2. Gedanken zu Development Environment

3. C++

4. Umgang mit Makros/Präprozessoren

5. Besprechung der Schnittstellen zwischen den Teams

6. Thread Aufbau
    * Threading-Libraries, sonst manuell implementieren (Scheduler-Thread mit Queues, Fehlerbehandlung, etc.)
        * Boost (für unterbrechbare Threads, etc.)
        * [Asynchnonous](https://github.com/henry-ch/asynchronous)


>TODO: Haben die Teams noch etwas, das sie besprochen haben wollen?