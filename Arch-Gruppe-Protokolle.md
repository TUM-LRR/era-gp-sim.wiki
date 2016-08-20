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

## 02.05.2016 Hangout

Es wurden Themen zur grundlegenden Architektur der Parser- bzw. Architekturgruppe, sowie zu den Schnittstellen zwischen diesen besprochen.

## Parser

Wir stellen fest, dass es keine *uniforme* Assemblersprache für alle Architekturen gibt. Im Falle von x86 gibt es sogar für die selbe Architektur zwei populäre Assemblerdialekte, [NASM](https://en.wikipedia.org/wiki/Netwide_Assembler) bzw. [GAS](https://en.wikipedia.org/wiki/GNU_Assembler), welche letztendlich jedoch den selben Maschinencode erzeugen. 

Die wohl einfachste und zugleich stupideste Möglichkeit in unserem Simulator all diese Syntaxen zu unterstützen wäre es, für jede Variation von Assembler einen eigenen, alleinstehenden Parser zu entwickeln. Jeder dieser Parser hätte als Aufgabe, einen abstrakten Syntaxbaum (AST) zur Verarbeitung im Architektur-Modul zu generieren. Offensichtlich würde diese Lösung eine hohe Code- und Arbeitsredundanz implizieren, da die grundlegende Arbeit des Parsers für jeden Dialekt die selbe ist.

Wir haben uns daher geeinigt, nach dem Model von modernen Compilern-Toolchains wie clang/LLVM einen *Frontend/Backend* Ansatz zu nehmen. Das Frontend hätte die Aufgabe, den spezifischen Dialekt in eine uniforme Representation (UR) zu überführen (vgl. [die IR von LLVM](http://llvm.org/docs/tutorial/LangImpl3.html)), auf welcher das *Backend* dann dialekt- und architekturunabhängig operieren könnte. Näheres dazu sei in den folgenden Sektionen erläutert.

### Frontend

Wir bezeichnen als *Frontend* jegliches Modul, dass Assemblercode einer bestimmten, nicht-uniformen Syntax in unsere UR überführt. Man nehme beispielsweise die abstrakte Operation "addiere zum Register A den Wert aus Register B". Diese Operation ließe sich in der NASM Syntax wie folgt ausdrücken:

```asm
add eax, ebx
```

Gleichzeitig würde dieser Befehl nach der GAS Syntax etwas anders aussehen:

```asm
add %eax, %ebs
```

Für einen Parser, der für eine bestimmte Syntax konfiguriert ist, sind diese beiden Ausdrücke vollkommen verschieden. Mindestens einer der beiden wäre sogar syntaktisch ungültig. Man kann jedoch sehen, dass es sich im Grundlegenden nur um kosmetische Unterschiede handelt. Wir stellen fest, dass wenn man den einen Ausdruck in die Syntax des anderen überführen würde, man denselben Parser für beide Befehle verwenden könnte. Das letztendliche Ergebnis wäre ein abstrakter Syntaxbaum, welcher ohnehin unabhängig von der Syntax wäre.

Genau dafür sei nun also das Frontend gedacht. Ein Frontend wäre ein Modul, spezifisch für eine Syntax geschrieben, dass einen Ausdruck in die UR übersetzt. Grundsätzlich fordern wir, dass diese Frontend ein Minimum an Arbeitslast und Logik benötigen sollte, um die Unterstützung einer Vielzahl von Syntaxen praktikabel zu machen. Ein Frontend müsste prinzipiell nur auf den Strings arbeiten und diese, z.B. über reguläre Ausdrücke, in die UR umschreiben. So könnten beispielsweise beide oben angeführten Ausdrucke so übersetzt werden:

```asm
add eax, ebx ; UR Syntax
```

Ebenso würden Macros in eine allgemeine Macro-Syntax umgeformt werden. Zusätzlich könnte man Meta-Informationen hinzufügen, die vom Backend oder anderen Modulen benötigt werden. Alle Umformungen wären jedoch rein syntaktisch. Wir distanzieren uns ganz klar davon, eine uniforme Assembler*sprache* mit eigenem Befehlssatz zu entwickeln. Wir entwicklen lediglich eine uniforme *Syntax*. So würde ein Befehl auch immer der selbe Befehl bleiben, und nicht in kleinere oder andere Befehle umgeformt werden.

Das Frontend kann in diesem Stadium schon syntaktische Fehler erkennen und an das GUI melden. Beispielsweise sind in der RISC-V ISA keine eckigen Klammern erlaubt, da es keine impliziten Speicherzugriffe gibt. Enthält RISC-V Code dennoch eckige Klammern, könnte das Frontend diesen Verstoß melden.

Da Frontends architekturspezifisch sind, fallen sie in den Aufgabenbereich des Architekturteams.

### Backend

Das Backend wird hauptsächlich vom Parserteam entwickelt. Hierfür werden wir uns zunächst eine UR, z.B. basierend auf Dreiaddresscodes, überlegen. Nachdem der nicht-uniforme Assemblercode vom Frontend in diese UR überführt wurde, hat das Backend als Aufgabe, für jeden Assemblerbefehl (in UR) einen abstrakten Syntaxbaum zu generieren.

Der Syntaxbaum besteht aus Knoten einer abstrakten Klasse `Node`. Möchte das Backend nun für einen Token bestimmten Typs, beispielsweise für ein Register, einen neuen Knoten erstellen und an den Baum konkatenieren, so bedient sich das Backend an einer Factory ([Abstract Factory Pattern](https://en.wikipedia.org/wiki/Abstract_factory_pattern)). Diese Factory wird von der Architektur (z.B. RISCV) an den Parser übergeben und besitzt Methoden wie `createCommandNode` oder `createImmediateNode`. 

## Architektur

Es ist Aufgabe der Architektur, den vom Backend generierten Syntaxbaum zu validieren und zu evaluieren.

### Knoten

Knoten im Syntaxbaum sollen hierbei vollkommen (bzw. soweit möglich) objekt-orientiert sein. Wir schlagen vor, dass sie im groben folgendes Interface unterstützen:

```C++
void validate();
Value evaluate();
enum_member type();
```

Insofern sollen sich Knoten also selbst rekursiv evaluieren sowie vorher validieren können. Hierfür müsste jedem Knoten mitgeteilt werden, welche Operanden, Wertebereiche, Datentypen usw. für ihn erlaubt sind. Auch sei angemerkt, dass jeder Knoten eine Verbindung zum Core oder dessen Speichermodell ([Delegate](https://en.wikipedia.org/wiki/Delegation_pattern)) benötigt, um Register- oder Speicherwerte anzufordern.

[Konzept von Erik](https://www.dropbox.com/s/8mj6op6o4qzsbz7/Entwurf%20Schnittstelle%20Parser%20Architektur.pdf?dl=0)

### Validierung

Die Validierung erfolgt auf dem Syntaxbaum selbst bzw. über den `validate` Methoden der Knoten. Da Syntaxbäume erwartungsgemäß klein und einfach sind, erwarten wir uns hiervon keine Performanceschäden.

### Evaluation

Die Evaluation eines Syntaxbaumes reduziert sich auf Grund der Objekt-orientierten Architektur der Knoten auf zwei Schritte:

1. Anfordern der Operanden
2. Ausführung des Befehls über den Core bzw. den Operanden.

Hierfür muss die Architektur bzw. die Knoten dann ebenso das Statusregister über den Core manipulieren können.

Pseudo-Code nach Konzept von Erik:

```C++
Function Zahl getValue(Core) {
Zahl sum1 = kind[0].getValue(Core);
Zahl sum2 = kind[1].getValue(Core);
Ref zielReg = kind[0].getRef();
Zahl erg = Core.performAdd(sum1, sum2)//alternativZahl
erg = (sum1 + sum2) mod x;
if(erg == 0) then Core.setFlag(ZERO, true);
if(erg < 0) then Core...
Core.store(zielReg, erg);
Return 0; //zb. Um anzuzeigen, dass kein Fehler}}
```

## Logistik

Zur gründlichen Besprechung aller Schnittstellen zwischen verbundenen Komponenten des Simulators schlagen wir weitere Gespräche bis Dienstag, 10.05.2016 vor, nämlichL

1. Core + Architektur, bzgl. des Zugriffs auf Speicher, Register, Befehlszähler usw.
2. Parser + GUI bzgl. Fehlerbehandlung
3. GUI + Core bzgl. deren Schnittstelle

## 07.05.2016 Hangout

Hangout mit Core Gruppe. [Protokoll hier](https://github.com/TUM-LRR/era-gp-sim/wiki/Core-Gruppe-%E2%80%93-Protokolle).

## 3.8.2016 Sprint Planning
**Anwesend [goldsborough](https://github.com/goldsborough), [0xdelta](https://github.com/0xdelta), [ErikP0](https://github.com/ErikP0), [yuriyarabskyy](https://github.com/yuriyarabskyy)**

Aufgaben für den Sommerblock/kommmenden Sprint bis 31. August 2016 (in zeitlicher Abfolge):

* Floating Point (Peter)
* Befehle integrieren (Erik)
* Fehlermeldungen (Lukas)
* Assemblierer integrieren (Yuri)
* Assemblierer testen (Yuri)
* Mul/Div (Erik)
* Assemblierer von Floating Point (Yuri)
* Spezielle 64 Bit Befehle (Erik)

Wenn Speichermodell von Core fertig:

* Branch/Jump Instructions (Peter)
* Load/Store AUIPC/LUI (Lukas)

## 20.08.2016

* Erik will Conversions von Tobias reinmergen.
* Fehlermeldungen laeuft gut
* Instruction Format soll in die Architektur Definition
* Assemblierung auf gutem Weg, bald in Review.
* Mul/Div etwas obskur in Spezifikation definiert, aber laeuft.
* Peter macht MemoryAccess + Branch/Jump
* Lukas macht Load/Store
* Lukas/Peter teilen sich 64 Bit Befehle auf ("w" Befehle, die mit Mul/Div zusammenhängen macht Erik)
* Yuriy macht Floating Point Assemblierung
* Lukas merged ValidationResult

* Next Sprint: 5.9.2016