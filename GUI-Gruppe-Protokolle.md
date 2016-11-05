# TODO

* Memory: Verstellbares Format [1] -> ([@Jibbow](https://github.com/Jibbow))
* Memory: Farben anpassen [3]
* Memory: Context-Spalte [3]
* Memory: Zoomen [3]
* Register: Daten über Roles verteilen -> In Progress ([@FelixOpolka](https://github.com/FelixOpolka))
* Register: Neue Input-Masken -> In Progress ([@FelixOpolka](https://github.com/FelixOpolka))
* Register: Buttons für globale Einstellungen
* Register: Zoomen [3]
* Register: Als Speicheradresse interpretieren [3]
* Register: Neue Beschriftung [o]
* Register: Geändertes Register hervorheben [2]
* Editor: Neue Fehlermeldungen
* Editor: Makros -> In Progress ([@FelixOpolka](https://github.com/FelixOpolka)) [1]
  * CORE: Methode für Makroinformationen
* Editor: Fehlerzeile [o]
* Editor: Extraspalte für Breakpoints und Makros
* Output: Sevensegment -> In Progress ([@FelixOpolka](https://github.com/FelixOpolka))
* Output: Text Console [1] -> ([@sabrie28](https://github.com/sabrie28))
* Output: Display [1] -> ([@ProfPille](https://github.com/ProfPille))
* Output: Buttons [1] -> ([@sabrie28](https://github.com/sabrie28))
* General: QML Key Codes to ASCII
* General: Hilfefenster [1]
  * CORE: Methode für Hilfeinformationen
* Snapshots: Snapshots laden/speichern [1] -> ([@janschopohl](https://github.com/janschopohl))
* General: Textfile laden/speichern [1] -> ([@janschopohl](https://github.com/janschopohl))
* General: Settings ()
* General: Anfangspositionen der Module
* General: Übersetzung


# Protokolle
## Datum: 28.04.2016 --- 12:00 - 14:00 Uhr

Raum: 01.08.022B

Anwesend: [@sabrie28](https://github.com/sabrie28), [@FelixOpolka](https://github.com/FelixOpolka), [@janschopohl](https://github.com/janschopohl), [@Jibbow](https://github.com/Jibbow)


Besprechung der grundlegenden Anforderungen an die GUI und die entsprechenden Schnittstellen und deren Umsetzungsstrategie.

###Features:

- Syntax Highlighting (QHighlighter)
- Autocomplete (QCompleter)
- Fehlermeldung (Links bei den Zeilennummern, inline per Popup -> mehrere Fehler gleichzeitig)
- Zoom: Layout muss sich gut anpassen -> Präsentationszwecke
- Search and Replace (natürlich mit Regex)
- Speicher Dreiteilen: Speicheradresse, Speicherwert, Kontextinfos als Verbindung zum Code (Core)
- Highligthing für Speicherblöcke (Programm, Stack, Daten)
- Speicher parallel in mehreren Fenstern anzeigbar
- Thread nur für die Oberfläche
- Fensterelemente beliebig verschiebbar (vgl. Blender)

Wie machen wir Register?

Styling per css

Bit-Darstellung: mit Seperator alle 1 Byte (Größe eines Bytes variabel)

Zentrale Umstellung zwischen den Zahlendarstellungen

Model View Presenter -> View reines QML, Logik in Presenter, Core ist unser Model

Qt Quick -> ja

###Daten vom Core:

- Entweder: Regex für Keywords (Highlighting)
  - von...bis
  - Keywords
- Oder: XML
  - von Parser im XML Format
- Autocomplete Keywords
- Fehlermeldungen (vom Parser)
- Symbolische Namen (Register, Marken)
- Zahlenumrechnung (binär zu float -> weiß nur die Architektur) -> alle Daten nur als String

###Features für andere Teams
(Wir haben uns viel überlegt und haben euch noch ein bisschen Arbeit verschafft, wenn ihr das machen wollt)

- Snapshot von Daten
- Speichern in einer Projektdatei (Registerzustände, Speicher)

## 04. Mai 2016 – 10:00 Uhr

Raum: 02.07.011B

Anwesend: [@sabrie28](https://github.com/sabrie28), [@FelixOpolka](https://github.com/FelixOpolka), [@janschopohl](https://github.com/janschopohl), [@Jibbow](https://github.com/Jibbow), [kreudom](https://github.com/kreudom), [DXIS](https://github.com/DXIS)

* Diskussion über die Notwendigkeit einer Frontend/Backend-Aufteilung des __Parsers__ mit Zwischenrepräsentation. Grundlegende Idee:
	1.  Frontend des Parsers: Umwandlung des Architektur- und Dialekt-abhängigen Codes in eines Architektur-abhängige, Dialekt-unabhängige Code-Form.
	2. Backend des Parsers: Umwandlung des Architektur-abhängigen Codes in einen Syntaxbaum.
	3. Architektur: Ausführung des Syntaxbaums.
* __Synatx-Highlighting:__ Parser erhält Keyword-Liste von Architektur; Parser verwendet diese Keywords um Regex-Ausdrücke zu erstellen, die Dialekt-spezifische Zeichen miteinbezieht (bspw. ``$``, ``%``).
* Überlegung über Notwendigkeit einer expliziten Trennung von __Data- und Text-Segmenten__ des Codes. Wie sollen Befehle der Art ``db``, ``dd`` etc. gehandhabt werden? 
	* Idee: Visuelle Aufteilung der Ausführung in Übersetzungsphase, bei der ``db``, ``dd`` etc. ausgeführt wird, und Ausführungsphase, bei der die echten Befehle ausgeführt werden. Sollte bei Gesamttreffen besprochen werden.
* __Präprozessor-Direktiven:__ Keine Ersetzungs-Direktiven. Allgemein eine Beschränkung der verfügbaren Präprozessor-Direktiven
* GUI benötigt __Marken__ und __Syntaxfehler__
* __Highlighting__ von Zeilen im Speicher, die in Registern referenziert werden

## 18. Mai 2016 - 10:30 Uhr

Raum 01.03.35A

Anwesend: [@sabrie28](https://github.com/sabrie28), [@FelixOpolka](https://github.com/FelixOpolka), [@janschopohl](https://github.com/janschopohl)

* Makros
  * Makros sollen grundsätzlich unterstützt werden
  * Makros werden an beliebiger Stelle im Code definiert und können mehrmals an anderer Stelle aufgerufen werden
  * Visuell wird ein Makroaufruf als einzelne Zeile dargestellt, die bei Bedarf vom User aufgeklappt werden kann, wodurch die Makrodefinition in-place eingeblendet wird. Dies ermöglicht u.a. die schrittweise Ausführung des Codes.
  * Die Zeilennummern sollen außerhalb des erweiterten Makroaufrufs sequentiell bleiben. Um Instruktionen innerhalb des erweiterten Makroaufrufs referenzieren zu können, soll ein Sub-Zeilenraum definiert werden
  * Beispiel: Ein Aufruf eines 10-zeiligen Makros in Zeile 5 erzeugt einen Sub-Zeilenraum von 5.1, 5.2, ..., 5.10.
  * Der Vorteil von Sub-Zeilenräumen ist die Möglichkeit Instruktionen innerhalb eines erweiterten Makroaufrufs zu referenzieren, während gleichzeitig der äußere Zeilenraum sequentiell bleibt und sich außerdem nicht bei Änderungen der Makrodefinition verschiebt.
  * Intern werden Makroaufrufe vom Parser erkannt und mit der Makrodefinition verknüpft. Die Kombination von Makrodefinition und zugehörigen Zeilennummern wird an die GUI weitergeleitet.


## Hangout am 5.6.16
Anwesend: [@sabrie28](https://github.com/sabrie28), [@FelixOpolka](https://github.com/FelixOpolka), [@janschopohl](https://github.com/janschopohl), [@Jibbow](https://github.com/Jibbow)

Wir helfen uns gegenseitig bei QML (einfach bei Slack im GUI-Channel)

Unsere Aufgaben:
 - Texteditor
 - Speicherbereich
 - Register
 - Snapshotverwaltung
 - Modul für spezialisierte Ausgabe:
    - 7-Segment
    - Display
    - LightStrip
 - ModulContainer  
 - Hilfe in Tooltips
 - Dummy Hilfe Modul
 - Menubar
 - Symbolleiste


 - Neues Projekt -> kleines Popupfenster mit Einstellungen (Speichergröße, Architektur, Pfad)
 - Tabbar mit den Projekten ganz nach oben
 - Fenster mit Projektdateien wird zum Anzeigen der Snapshots verwendet

#### Zuteilung:

 - Fenstermanagement und Container und Toolbar: zusammen
 - Register: Felix
 - Editor: Jan
 - Speicherbereich: Andi
 - Snapshot, Dummy für spez. Ausgabe: Sabine

#### konkrete Aufgaben:

 - Editor: Syntaxhighlighter, Zeilennummern, Hervorhebung aktueller Zeile, Prototyp für Fehlermeldungen
 - Register: Anzeige von Registerinhalten, Aufklappen von Unterregistern, Dropdown-Liste für Zahlenformate
 - Speicher: Tabelarische Anzeige der Speicheraddressen und Speicherinhalten, Bedienelemente für Speicherformate
 - Snapshot: Liste von Snapshots, Snapshot-Objekte mit Bedienelementen
 - Dummy für Ausgabe: Dropdown-Liste
 - Container: Modulmanagement, Anzeige der verschiedenen Modulmanagement
 - Toolbar: Buttons
 - Menubar: Prototyp


## 10.07.2016

### Window-Layout
  * GUI-Repository aufräumen

### Editor
  * Beschränkung auf einzelne Editor-Instanz
  * Probleme bei der Umsetzung von Hilfe-Tooltips.
  * Lösungsvorschlag: Bei Änderung am Text Tooltips neu erstellen.

### Schnittstellen
  * Sprint: Schnittstellen für jede Komponente überlegen.
  * Models für einzelne Komponenten über Facade zu einheitlichem Objekt zusammenfassen.
  * Kommuniziert über öffentliche Schnittstelle mit Core.

### Sprint-Aufgaben
  * Branches aufräumen [Alle]
  * GUI-Repository aufräumen [Sabine, Jan]
  * Core-Schnittstellen für Komponenten entwerfen [Alle] => Mi, 10:00 Uhr
  * QML-Models für Komponenten erstellen [Alle] => Planung erfolgt am Mi 13.07.2016 10:00 Uhr

### Nächstes Treffen
  * Mittwoch 13.07.2016 10:00 Uhr