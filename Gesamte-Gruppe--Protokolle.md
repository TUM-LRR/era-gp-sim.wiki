# Protokolle bei Treffen der gesamten Gruppe

## Protokoll vom 29.12.2016
Protokoll: @janschopohl

- Entwicklerbericht: 
   - Einführung 
   - Anleitung zur Erweiterung (z.B. Erstellung von Architekturen)
   - Beschreibung der Schnittstellen 
   - Beschreibung der verschiedenen Module
                   
- Userdokumentation: 
   - Konfiguration
   - Programmfunktionen
   - Erklärung von Fehlermeldungen, Warnungen und Hilfe

- Zeitplan/Vorgehen: 
   - Peter erstellt template
   - TODO: Aufgabenaufteilung (innerhalb der Gruppe)
   - erst Bericht schreiben, dann Präsentation daraus erstellen

- Präsentation: 
   - Repräsentant für jedes Modul
   - Peter erstellt template

## Protokoll vom 22.12.2016
Protokoll: @FelixOpolka

* Bugs/ Verbesserungsvorschläge:
  * Rendering Mode von Hilfe
  * Resizing des gesamten Fensters
  * Labels statt Text
  * NumericUpDown an System anpassen
  * Farben bei Outputs/Inputs
  * Einheitliche Schriftgrößen
  * Schrift bei Memory zu klein
  * Text-Felder Hintergrund verstecken
  * Shortcuts einbauen
  * Dauer vom Reset-Button (Issue: #215)
  * Eingaben anpassen
  * Konfiguration
  * Projekt gesamt speichern
  * Speicher 64bit ermöglichen (Issue: #232)
  * GUI-Konsistenz

* Abschlussformalitäten:
  * Projektleiterbericht:
  * Entwicklerdoku: Wie kann eine andere Gruppe das Projekt weiterführen. Wie ist es aufgebaut (von Architektur her). Allgemeine Beschreibung. Bspw. wie man x86 implementieren würde. Bspw. wie läuft das mit Sub-Registern. Adressierungsarten. An Beispielen erklären (bspw. Addition, etc.) Jeder soll Teile des Berichts schreiben (des gesamten Abschlussberichts = Alle 3 Teile).
  * Anwenderdoku: 
  * Präsentation Ende Januar (31.01) in dieser Woche
  * TEX-Dokumentation
  * Präsentation: Aus allen drei Sichten (Projektleiter, Entwickler, Anwender). Highlights aus Abschlussbericht. Demo. Hübsche Diagramme der Architektur. High Level. Evtl. nur 4 Leute (aus jeder Gruppe einer) vortragen, die anderen mehr. Termine Mo, Di.


## Protokoll vom 15.12.2016
Protokoll: @goldsborough

# 15.12.2016

* Architektur mehr oder weniger fertig.
* `SignedRepresentation` sollte in die `Architecture` rein.
* Lukas macht sein Feature fertig.

* Daniel merged sein Feature (`hotfix/memory`) bald.
* Wir sollten CoreDumps auf Travis einschalten, um die Queue zu beobachten.
* Falls die Lockfree queue nicht loesbar ist, verwenden wir die `LockingQueue`.
* Floats keine Priority.

* Peter macht Stylesheets
* GUI sollte die meisten Features bis naechste Woche schaffen.
* Sabine uebernimmt Tobias Features.
* Wir wollen noch vor den Weihnachtsferien ein Treffen mit der ÜL machen.


## Protokoll vom 26.11.2016
Protokoll: [Jibbow](https://github.com/Jibbow)

Wie weit ist der Parser? 
Parsen mit mehr als 3 Argumenten (behebt auch Bug mit Anführungszeichen und Komma)
Makros wurden bearbeitet: beim Ausführen wird in die Makros gesprungen. Problem: build-in Makros (Pseudoinstruktionen) haben keine Zeilennummern.
Lösung: Pseudoinstruktionen sollten vorher in einem extra Schritt übergeben werden. Somit kann das Problem mit dem Hineinspringen und den Zeilennummern behoben werden. Dann noch einige kleine Anpassungen im Editor.

### Architektur: 
 - sign representation 
 - Pseudoinstruktionen sind im review
 - Hilfetexte sind verfügbar über den Instruction-Knoten direkt für die GUI. Dazu muss die GUI direkt an die Knotenrepräsentation herankommen. Hilfetexte erst nach dem Parsen verfügbar. Es würde aber reichen nur eine Zeile zu parsen. Befehl muss nicht vollständig sein, aber die Hilfe kann trotzdem angezeigt werden.
 - Vielleicht werden noch floating points implementiert. Im Moment werden die Instruktion Nodes dazu implementiert. Flag-Register in der GUI sollte dazu funktionieren. Die Hälfte der floating-point Instruktionen sind schon implementiert. Ein float parser existiert schon in Grundzügen, wird aber nicht verwendet.
 - Bugfixes haben aber die höhere Priorität.
 - Tobias könnte auch noch in der GUI helfen.

Wir haben nicht mehr viel Zeit. Bis nach den Weihnachtsferien sollte alles fertig sein (inklusive Doku). Für floats soll nur die Grundlage geschaffen werden, werden aber wahrscheinlich nicht auf den master kommen. Dies kann zu einem späteren Zeitpunkt noch gemacht werden.
Jeder darf für jeden reviews machen ;)

### Core:
 - Serialisierung ist fertig
 - Text vom Editor kann gespeichert werden
 - Snapshots ist fast fertig
 - kleiner Bug. Fix dazu: callback für den Start der Ausführung eines Programms
 - Fehlermeldung für das Schreiben in invalide Speicheradressen müssen noch gemacht werden (mit schon vorhandenem Runtime Error)

### GUI:
 - Output im review (mit Lightstrip). Fertig für den master. Danach können alle anderen Outputs in den review.
 - issue Tooltip closed
 - Pixel Display: Bild wird in C++ erzeugt und angezeigt. Es ist schwierig dafür auf einem boolean array zu arbeiten. Wunsch nach direktem Speicherzugriff.
 - Memory: soweit alles in Ordnung. Aufgrund von Bugs in QML leider etwas verzögerter Fortschritt. Änderung auf enums statt strings für das Speichern der Repräsentation wird nach hinten gestellt. Farbige Speicherzellen fehlen noch.
 - Frage nach Fortschritt von Konsole und Input
 - Makros im Editor sehen gut aus; aber Syntax highlighting fehlt noch. Sollten bald ins review kommen.
 - Fehler beim Speichern (gcc bug) -> Workaround
 - Wie weit ist der Fortschritt bei den Mouse Inputs in der GUI?
 - 7-Segment fertig
 - Snapshot frontend fertig
 - String formatting vom der Architektur muss noch gemacht werden
 - Translator muss noch eingebunden werden (in C++)
 - die offenen TODOs aus dem Wiki können auch noch von anderen abgearbeitet werden
 - Snapshots müssen noch importierbar gemacht werden oder besser: einen bestimmten Ordner durchsuchen und alle laden.
 - Speichern von gesamten Projekten. Snapshot + Sourcecode in einem Ordner (plattformunabhängiges erstellen von Dateien und Ordnern über Qt)
 - Projektname am Anfang ist im Moment noch leer und kann leer gelassen werden
 - stylesheets für die GUI sollten noch gemacht werden
 
Mehr Kommunikation als im November. In den Weihnachtsferien muss der Bericht geschrieben werden. Innerhalb der Teams auch mehr Kommunikation


## Protokoll vom 18.10.
#### Treffen mit der Übungsleitung
Anwesend: alle, bis auf Peter und Tobias, Protokoll: [Jibbow](https://github.com/Jibbow)

## Status Quo: Vergleich des Projektplans mit dem aktuellen Fortschritt

### Arch:
Befehlssatz komplett; auch mit Multiplikation und Division und getestet. Außerdem Assemblierung in Binärdarstellung fertig.

### Parser:
etwas im Verzug, da der Speicherzugriff lange Zeit nicht verfügbar war. Oktober muss deshalb als Puffermonat genutzt werden

### Core:
GUI wird gerade mit dem Core integriert. Parsen sollte theoretisch möglich sein; allerdings verhindert dies ein Bug.
Auch der Memory sollte in den nächsten Tagen integriert werden.

### GUI:
Generell sehr weit, allerdings müssen die Register und der Speicher noch komplett angebunden werden.

Die letzten 5 Tage wurde die Integration der Programmteile vollzogen; allerdings gab es dabei einige Probleme.
Außerdem sind auf dem Master bisher alle Tests (lauffähig) und alle Teile, bis auf die GUI

##Präsentation der GUI:
neu ist der Startscreen zum Auswählen der Architektur und des Parsers für das Projekt. Die Werte sind dabei dynamisch als JSON hinterlegt.

##Wann können wir erwarten, dass der Master kompiliert und läuft?
in zwei Wochen!
Schnittstelle zwischen Core und GUI muss noch verbunden werden. Ansonsten funktioniert die GUI und der Core einzeln. Callbacks existieren schon, aber müssen noch korrekt aufgerufen werden.

## Was ist an Fehlerkorrekturarbeiten zu erwarten?

Von der GUI aus sollen noch die verschiedenen Ausgabemodule erstellt werden.
Außerdem noch Themes. Beides allerdings sollte als Feature gezählt werden.
Der Fokus liegt in den nächsten zwei Wochen auf dem Fertigstellen der Basisfunktionalität.


## Besprechung der weiteren Ziele im Oktober:

### Arch:
Floating Point Befehlssatz wird zeitlich schwierig. BigInt wird wahrscheinlich zu komplex; Entscheidung gegen BigInt, da 128bit von RISCV nur am Rande erwähnt wird.
Entscheidung erst einmal gegen die Allgemeinheit und für konkretere Implementierungen, da sie in den Anfangszeiten sehr viel Zeit gekostet haben. (dazu zählen variable Bytegrößen und RISCV Extensions). Somit: Unterstützung der Integration der GUI und Code-Refactoring. Evtl. Hilfe bei den Snapshots eines Projekts.

### Core:
Speichern der Snapshots, da direkte Serialisierung der Daten einfach möglich. Fokus auf Lauffähigkeit des Programms. Dann Serialisierung des Projekts (Daniel).

### Parser:
wird mit den gestellten Aufgaben (Direktiven) fertig. Unterstützung der anderen Teams.

### GUI:
Serialisierung mit dem Core. Ausgabeanzeigen machen. Bisheriges Problem: von der GUI steht schon viel, aber die API-Aufrufe müssen noch vereint und vervollständigt werden.


## Ausblick auf November:

### GUI: Ausgabemodule werden sich bis in den November ziehen.
Mindestens die gleichen Ausgabemodulen wie bei Jasmin. Mehr sind aber besser.

Zusätzliche Architektur sollte aus Zeitgründen fallen gelassen werden.
Fließkommarechnung ist ein nice-to-have. Aber die Lauffähigkeit und Korrektheit hat deutlich Vorrang.
"Jasminsleep" und weitere eigene Befehle sind gern gewünscht; hängt aber von dem Fortschritt des Projekts ab.
Tasteninput sollte möglich sein (auf eigenen Befehlen, da eine "echte" Tastatur zu kompliziert werden) -> wird von der Architektur umgesetzt, evtl. Tasten in der GUI.  
Aber es sollte auf den Zeitplan geachtet werden.
Eigener Befehl, damit man programmatisch einen "Fehlerdialog" in der GUI anzeigen kann.
Auf jeden Fall soll eine Interaktion mit dem laufenden Programm möglich sein.

## Organisatorisches:
Tobias fehlt grundlos seit dem Urlaub.
Yuri hat zur Zeit viel zu tun und fällt vielleicht weg.
Abschlussbericht Ende Januar (letzte Januarwoche)
Somit fällt das Schreiben des Abschlussberichts und das Vorbereiten der Präsentation auf Januar.
Projektdokumentation, Projektleiderdokumentation und Anwenderdokumentation (sollte Umfangreich sein, Beispielprogramme, Fehlermeldungen beschreiben)
Dezember: bughunting
Im November sollten die letzten Features implementiert werden. Danach Freeze! Prioritäten siehe weiter oben.

#### Namensvorschläge: Pain, Intaqt, Plasmin

Pseudoinstruktionen in RISCV? call, jump, branch-Instruktionen...
Hierbei werden mehrere kleine Instruktionen kombiniert, damit die anderen richtig funktionieren.
live-Ersetzung im Editor? Anzeige von zwei Befehlen für den Nutzer? Oder so wie ein Makro umsetzen?


noch 6 Wochen zum Arbeiten!


##Protokoll vom 6.7.2016
###Allgemeines Treffen zur Besprechung der bisherigen Arbeit

Anwesend: alle; Protokoll: [Jibbow](https://github.com/Jibbow)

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
[Jibbow](https://github.com/Jibbow): Memory-Component und NumericUpDown. Dynmaschine Anzahl an Speicherzellen (über Model geregelt). NumericUpDown als vollständig fertige und wiederverwendbare Komponente.  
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

**Anwesend**: [@goldsborough](https://github.com/goldsborough), [@0xdelta](https://github.com/0xdelta), [@yuriyarabskyy](https://github.com/yuriyarabskyy), [@ErikP0](https://github.com/ErikP0), [@DXIS](https://github.com/DXIS), [@kreudom](https://github.com/kreudom), [@TobiasHoll](https://github.com/TobiasHoll), [@ProfPille](https://github.com/ProfPille), [@janschopohl](https://github.com/janschopohl), [@sabrie28](https://github.com/sabrie28), [@FelixOpolka](https://github.com/FelixOpolka), [@Jibbow](https://github.com/Jibbow)

### Gruppenaufteilung

- Das "Arch"-Team, welches sich um die Implementierung architekturspezifischer Eigenschaften kümmert (primär RISC V).  
Mitglieder: [@goldsborough](https://github.com/goldsborough), [@0xdelta](https://github.com/0xdelta), [@yuriyarabskyy](https://github.com/yuriyarabskyy), [@ErikP0](https://github.com/ErikP0)

- Das "Parser"-Team, das für das parsen der Eingabe zuständig ist.  
Mitglieder: [@DXIS](https://github.com/DXIS), [@kreudom](https://github.com/kreudom)

- Das "Core"-Team, das die Grundfunktionalität des Interpreters implementiert.  
Mitglieder: [@TobiasHoll](https://github.com/TobiasHoll), [@ProfPille](https://github.com/ProfPille), [@janschopohl](https://github.com/janschopohl)

- Das "GUI"-Team, das für die Oberfläche und die Nutzerinteraktion zuständig ist.  
Mitglieder: [@sabrie28](https://github.com/sabrie28), [@FelixOpolka](https://github.com/FelixOpolka), [@janschopohl](https://github.com/janschopohl), [@Jibbow](https://github.com/Jibbow)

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