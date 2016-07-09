# Protokolle bei Treffen der gesamten Gruppe


##Protokoll vom 6.7.2016
###Allgemeines Treffen zur Besprechung der bisherigen Arbeit

Anwesend: alle; Protokoll: [ERA-Andi](https://github.com/ERA-Andi)

### Architektur
[goldsborough](https://github.com/goldsborough): Arbeit am Architekturprojekt.
Modell zur allgemeinen Beschreibung der Architektur. 
Architektur besteht aus extensions, die wieder aus units bestehen.
Ein Unit ist dabei zB ein Register. Subkomponenten möglich.
Außerdem zur Architektur: instructions
Zudem auch noch andere Informationen wie Endianess
Definition der ISA: in einer seperaten Datei unter isa/riscv.isa in yaml mit Umwandlung zu json. Extensions einfach möglich (zB: 32bit zu 64bit)
Auswahl in der GUI: welche Architektur und welche Extensions? Wird dann in der architecture-brewery erstellt.  
[0xdelta](https://github.com/0xdelta): Abstrakter Syntaxbaum:
Abstrakte Klasse: AbstractSyntaxTreeNode mit getValue() validate() und assemble()
Verschiede Typen für TreeNodes im NodeType
Viele TODOs bzw. Dummies. Sollte sich in den nächsten Monaten bessern, wenn die entsprechenden Klassen vom Core da sind.
Es werden wahrscheinlich eineige Änderungen vorgenommen, da einige Sachen noch hard gecoded sind.  
[yuriyarabskyy](https://github.com/yuriyarabskyy): Übersetzung von Befehlen in Bitstrings für den Hauptspeicher:
Sechs verschiedene Instruktionsformate für RISC-V
Noch keine Tests möglich, da die MemoryValues im Core noch nicht im Master sind.  
[ErikP0](https://github.com/ErikP0): NodeFactory mit fünf Knotentypen -> 5 verschieden Factory Klassen (nur 3 davon in Benutzung)
Zwei NodeFactories sind noch pseudo-Klassen, da ein paar Klassen vom Core fehlen
Token wird auf Lambda gemaped.
FactoryCollection deligiert spezifische Aufrufe auf die einzelnen Knotentypen

### Core
[TobiasHoll](https://github.com/TobiasHoll): grundlegendes Threading. Kommunikation über threadsichere Task-Queues für das gesamte Projekt (zB GUI->Core)  
[janschopohl](https://github.com/janschopohl): TaskScheduler für die Task-Queues
Zugriff immer nur über den Proxy, nie über den servant. Umwandlung per Makros  
[ProfPille](https://github.com/ProfPille): Register, Speicher. Speicher als vector<bool>
Probleme mit Vector<bool> => soll noch in char-Array umgewandelt werden.
Fehler beim Kopieren der Registerwerte (Länge geht verloren). Diskussion: Warum müssen die Werte beim Lesen und Schreiben überhaupt kopiert werden? Muss genauer betrachtet werden. MemoryValue ist noch im Review, weswegen er noch nicht im Master ist. Interface sollte bald auf den Master, damit die anderen Teams weiterarbeiten können. Methoden zum Konvertieren in die verschiedenen Speicherformate müssen noch gemacht werden.
Register sind über Strings identifizierbar. (umfangreiche) Tests sind gut, müssen aber noch korrigiert werden.
Anmerkung: Clang-Format verwenden.
Interfaces (va. für MemoryValue) sollte möglichst bald hochgeladen werden.
Ziel: Alles funtionsfähig. Danach die Integer-Arithmetik

### Parser
[DXIS](https://github.com/DXIS): Alle Features schon im Master. Zwischenformrepräsentation wird in Endrepräsentation transformiert.
Operationen spalten sich auf in Direktiven und Maschineninstruktionen.
Jede Operation hat eine Methode execute() zum Verarbeiten. Kompilierstatus enthält alle aufgetretenen Fehlermeldungen. Symboltabelle enthält alle Konstanten.
Sogar zyklische Konstantendefinitionen sind beachtet mit einer maximalen Rekursionstiefe.
Überprüfung der Symbole auf valide Namenskonvention und doppelte Definition. Ersetzung der Symbole mit Beachtung der Änderungen. Idee: Interpretation als Graph und dann auf zyklen Prüfen?
Argumente sind in Quelle und Ziel unterteilt. 
Wie geht es weiter: Generierung des Syntaxbaums. (evtl: Shunting-Yard Algorithmus statt Parser-Generator)  
[kreudom](https://github.com/kreudom): Parsen der Eingabe. Schnittstelle zur GUI
nächster Schritt: Parsen

### GUI
[janschopohl](https://github.com/janschopohl): Editor mit Syntaxhighlighting und Zooming. Fehler können angzeigt werden. Zooming musste manuell gemacht werden.
Syntaxhighlighting: Liste mit Keywords + Art des Highlightings in einer KeywordRule-Struct.
GUI wird auf dem Laptop gezeigt  
[ERA-Andi](https://github.com/ERA-Andi): Memory-Component und NumericUpDown. Dynmaschine Anzahl an Speicherzellen (über Model geregelt). NumericUpDown als vollständig fertige und wiederverwendbare Komponente.  
[FelixOpolka](https://github.com/FelixOpolka): Register mit Unterregistern über TreeModel in C++ mit RegisterData.  
[sabrie28](https://github.com/sabrie28): SplitView zur dynamschinen Darstellung der Fensteraufteilung.
Toolbar: hübsche Buttons und Icons von FelixOpolka.
Menubar mit dem TabView für die verschiedenen Projekte.

### Besprechung der vergangenen Ziele
Alle Gruppen: zu großen Teilen erreicht. Wichtige Teile der Dokumentation zur Verwendung von Komponenten/Schnittstellen sollten aufgeschrieben werden.
Parser: muss noch ein bisschen weiter Arbeiten
Core: MemoryValue muss unbedingt bald fertig werden.

### Besprechung des nächsten Monats
Alle Ziele wie besprochen sollten erreichbar sein.

### Anmerkungen zu Tests
Keine Adminrechte für uns. Aber Marcel macht alles, was wir brauchen.
Google-Tests im Tests Order läuft über cmake. Bei jedem commit werden die Tests online ausgeführt. Peter wird seinen Branch demnächst mergen; dort sind die Tests enthalten.
Auf jeden Fall immer viele Tests schreiben.

### Anmerkung zu Reviews
 - Beim Review: Ausführen, testen, Clang-Format überprüfen.
 - Dateinamen: Wörter durch '-' Trennen.
 - Doxygen: kein '@' sonder einen '/' verwenden.
 - Default-Konstruktoren gerne weglassen.
 - includes relativ zum include-Ordner (mit Gänsefüßchen bei eigenen Dateien)





##Protokoll vom 02.06.2016

Festlegung: vor jedem Meeting wird ein Protokollführer ausgemacht. Das bin dann heute wohl ich :)

Welche Funktionalität wollen wir haben?
 -> Reicht uns Jasmin? Oder wollen wir mehr?

###Soll unser System _adressbasiert_ oder _zeilenbasiert_ sein? 
 **Adressen:** man kann echte Programme schreiben. 

 -  Jedes mal neu kompilieren und das Programm in den Speicher schreiben? Ist das für uns machbar? 
 -  Adressbasiert wirft einige neue Probleme auf (Ändern des Codes während der Laufzeit nicht einfach möglich). Die Zielgruppe würde sich vergrößern: nicht nur Lehre, sondern auch vielleicht weitere Reichweite. 
 -  Man könnte auch gleich object-Dateien laden und ausführen. Die Binärdarstellung würde v.a. bei RISC V sehr komplex werden. Ausführung: Assemblieren - im Speicher - dann disassemblieren - dann Ausführen? 
 -  Wie wird mit selbstverändernden Code umgegangen werden? Ist der Speicher des Programms nach dem Compilieren noch veränderbar? ->Nein! Code im Speicher in Binärform darf nicht editierbar sein. Code im Speicher nur als "kosmetischen" Zusatz für die Lehre.  
 -  Wie sollten wir die visuelle Verbindung zwischen Code und Speicher darstellen? 
 -  Wie sollen wir Sprünge (Zeilen oder Adressen) machen? ->Labels Zeilenweises Ausführen von Programmen? ->gleichzeitig im Code und im zugehörigen Speichersegment; sehr interessant in der Lehre. 
 -  Wie bekommen wir den Binärcode? Die Architektur kümmert sich darum. Soll ein externer Assemblierer eingesetzt werden? 
 -  Wie wird der Befehlszähler angezeigt? Befehlszähler sperren? RISC V kann den Befehlszähler verändern. Nur für Nutzer sperren? Was tun, wenn der Befehlszähler an der falschen Stelle ist?
 -  Der Teil im Speicher, in dem das Programm steht, soll ausblendbar sein.
 -  Was passiert mit Hardwarebeschränkungen? Wenn das Programm größer ist als der verfügbare (eingestellte) Speicher? ->Fehlermeldung
 -  Multiprojekte: Jedes Projekt im Core verwaltet (auch andere Architektur). Durch Tabs in der GUI manifestiert. TODO: muss noch ausführlicher in die Spec
 -  Speichern: Am Ende per Serialisierung

###Projektvision:

 -  Wir wollen auch echte RISC V Assemblerprogramme ausführen können
 -  Minimum: Alle Programme aus der Zentralübung + alte Klausuren ausführbar (in RISC V übersetzt)
 -  So flexibel, dass wir mit echte Adressen arbeiten können.

###Was wir falsch gemacht haben:
In manchen Teilen haben wir unsere Ziele vielleicht zu hoch gesetzt. Wir bräuchten gar keinen eigenen Parser (RegEx würde reichen). Wie machen wir das mit RegEx? Kann C++ das? Was brauchen wir für RISC V? Wir würden beliebige Schachtelung mit Klammern verlieren? Arithmetische Ausdrücke? Brauchen wir dann überhaupt noch BoostSpirit? Was ist mit anderen Parsergeneratoren? Was ist mit fertigen RISC V Parsern/Compilern? 
Schlussfolgerung: Wir wollen einen Parsergenerator, aber BoostSpirit bringt zu viele Abhängigkeiten mit. Boost wurde hiermit aus dem Projekt ausgeschlossen.

> Einschub: std_thread sollte uns auch reichen und die Kommunikation über globale geteilte Variablen sollte auch genug für uns sein. Außerdem könnten Qt Threads Abhilfe schaffen. Muss dann überall auf threadsicheren Code geachtet werden (Fehleranfälligkeit)? `ActiveObjectPattern` als Abhilfe. Diskussion: Warum brauchen wir Threads eigentlich? Nur für Nebenläufigkeit; nicht für parallele Datenverarbeitung.


###Projektmanagement
Wir haben bis November/Deszember Zeit. Danach: Nachbearbeitung, Dokumentation, Präsentation.  
Wir haben von jetzt an 6 Monate Entwicklungszeit.

Jeden Monat: Roadmap für die Ziele und kurze Besprechung, was mir gemacht haben. Alle zwei Wochen: Treffen der Teams mit Besprechung für das Monatsziel.

Dokumentation im Code ist sehr wichtig!

###Ziele:

 -  Monat 1 (Ende Juni): 
    - GUI: Oberfläche soll in Anfängen (Mockup) stehen: Text (Highlight, Zeilennummer), Speicher, Register.
    - Architektur: ein bis zwei Befehle implementiert. Architektur wird definiert; Syntaxbaum sollte definiert und für den Parser benutzbar sein (Dummyknoten).
    - Core: Speicherdummy; Registerdummy (gleiches Interface); grundlegendes Threading. Insgesamt: Grundarchitektur sollte stehen; Wrapper für Bitset (typedef); einfache Datentypen (Integerdatentyp) für Speicher -> Speicherzellenwertobjekt
    - Parser: parsen mit RegEx; Grundlegende Befehle in einen Syntaxbaum
 -  Monat 2 (Ende Juli - Klausurzeit!)
    - GUI: Kommunikation mit dem Core (Datenupdates) als Prototyp
    - Architektur: Alle Befehle implementiert; Syntaxbaum fertig
    - Core: Speichermodell für RISC V; eigentliche main-loop; Schnittstelle mit GUI; Threading
    - Parser: alle Befehle
 -  Monat 3+4 (Ende September)
    - Parser: Direktiven parsen; Speicher fertig; Labels, Konstanten
    - Architektur: Befehlformatsumwandlung in binät; Implementierung von RISC V fertig; Multiplikation, Division
    - Core: Basis erweitern; BigInteger; variable Speicherzellengröße; ziemlich fertig
    - GUI: Kommunikation mit dem Core (Datenupdates); Zeilenweise durchsteppen; Programme ausführbar (von GUI Seite); Kontextinformationen im Speicher per Callback; Fehlermeldungen
 -  Monat 5 (Ende Oktober)
    - GUI: Serialisierung von GUI; spezialisierte Ausgabe (z.B. 7-Segment-Anzeige)
    - Core: Serialisierung von Speicher
    - Architektur: Floats + Operationen
    - Parser: Aufteilung auf andere Teams
 -  Monat 6 (Ende November)
    - Alle:  eigene Archtitektur schreiben (so ca. 3 Befehle) Marcel-V: mighty architecture extended language
 -  Dezember und Januar:
    - Dokumentation; Code Cleanup; Bericht; Präsentation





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