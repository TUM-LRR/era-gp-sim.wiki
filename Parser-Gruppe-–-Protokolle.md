# Protokolle der Parser-Gruppe

## 20.04.2016 – 10:00 Uhr

**Anwesend**: [@kreudom](https://github.com/kreudom), [@DXIS](https://github.com/DXIS)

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

## Treffen am 07. Mai 2016 – 18:00 bis 18:37 Uhr
**Anwesend**: [@kreudom](www.github.com/kreudom), [@DXIS](www.github.com/DXIS)

* Besprechen der UR-Syntax:
 * Vorschläge:
   1. Konvertieren des dialektabhängigen Textes in einen dialektunabhängigen String mit einfachem Format: Befehl, Ziel, Parameterliste
   2. Folgende Konzeptzeichnung: ![Die Konzeptzeichnung](http://home.in.tum.de/~schnelle/era-gp-sim/UR.jpg)
     * Modell #1 entspricht der vorgeschlagenen Textersetzung.
     * Modell #2 geht schon ein bisschen weiter und fügt die Strings in eine Datenstruktur ein (da ja das Frontend für die Stringkonvertierung die einzelnen Bausteine erfassen muss, ist dies kein weit entfernter Schritt, gleich in die Zieldatenstruktur zu konvertieren).
     * Modell #3 geht hier noch weiter: Da ja die Direktiven auf ein einheitliches Format gebracht werden müssen (also z.T. Befehlsnamen angepasst), kann man diese auch gleich in eine Klasse gießen (mit kleinen Verallgemeinerungen, z.B.: Konstanten fallen dabei unter Textersetzung, die auf die Domäne der Argumente beschränkt sind und werden dann mit dem Argument als ganzes ausgewertet). Die Direktiven können sich dann selber „ausführen“.
     * Die konsequente Weiterentwicklung wäre dann Modell #4, sodass das Frontend noch eigene Direktiven definieren kann.
     * Zwar ließen sich Schritte #2 und #3 auch im Backend realisieren, würden jedoch wahrscheinlich unnötig den Aufwand erhöhen.
 * Einigung auf Methode #3 von Vorschlag 2 mit Erweiterung: Frontend soll bei Bedarf Befehle hinzufügen können (d.h. die Schnittstelle muss entsprechend allgemein gehalten werden)
 * Dann 2-Pass-Transformation (wie in der Vorlesung gelernt):
   1. Sammeln der Labels und Direktiven
   2. Ausführen der Direktiven, Einsetzen von Makros und Konstanten, Argumente zu Syntaxbaum konvertieren, Daten in Speicher einfügen
 * Am Ende: UR-artige Datenstrukturen (mit Datei, Zeile, Operation, Quellen, Ziele, keine Labels), mit der Änderung, dass keine Direktiven vorhanden sind und die Argumente als Syntaxbaum vorliegen, auf Nachfrage werden Operationen an die Architektur weitergegeben 
* Schnittstellenbesprechung (Use Case-Diagramm, anyone? ^^): Core fragt an, ...
 * ... wenn der Text geparsed werden soll:
   * Entweder Übergabe des gesamten Textes als `std::string`
   * oder nur Übergabe der Änderungen in einem noch nicht definierten Format, die veränderten Zeilen werden dann durch Front- und Backend geschickt 
 * ... falls die Architektur einen Befehl benötigt
 * ... wenn die GUI das Syntax-Highlighting erfragt
   * dazu sind natürlich die Befehle von der Architektur nötig, die wir entweder erfragen oder uns übergeben werden
   * das Frontend erstellt damit die Regexes und gibt diese an die GUI weiter
   * die Regexes sind dabei vorerst nur Strings nach der Qt-Regex-Syntax.
 * ... wenn die GUI nach Fehlern im Parsen fragt (evtl. als Rückgabewert von erstem Aufzählungspunkt): Dank Zwischendarstellung/UR genaue Zeilen- und Dateiangaben möglich  
* Für das nächste Treffen: Besprechen, wie Speicher beim Core reserviert werden kann
* Nächstes Treffen der Parser am Mittwoch, 10:00 Uhr: Thema v.a. das zu schreibende Dokument, eventuell schon bis dahin mind. ein paar Passagen vorbereiten!


# 11. Mai 2016 – 10:17 bis 10:17 Uhr
**Anwesend**: [@kreudom](www.github.com/kreudom), [@DXIS](www.github.com/DXIS)
* Nichts zu besprechen! :(
* Wir haben beschlossen, in Anbetracht unserer verfügbaren (personellen) Ressourcen (genau 2 Leute), `boost::spirit` als Parser-Generator zu bevorzugen, sind aber auch nicht davon abhängig


# 18. Mai 2016 – 10:20 bis 10:31 Uhr
**Anwesend**: [@kreudom](www.github.com/kreudom), [@DXIS](www.github.com/DXIS)

**Thema**: Dokumentation – Teil der Parser
* Generell: Endzustand beschreiben, höchstens kurz auf Zwischenentwicklungen eingehen, dann aber mit Verweis, dass diese verworfen wurden und Gründe angeben
* Zu berücksichtigende Punkte:
 * Funktionalität:
   * Weshalb ein separates Parser-Modul?
   * Was soll es als Funktion erfüllen? (hier noch keine implementierungsspezifischen Details, nur Schnittstelle beschreiben)
 * Umsetzung/Aufbau:
   * Wie ist der Parser strukturiert?
   * Wie wollen wir die Funktionalität umsetzen?
   * Wie wird mit Labels verfahren?
   * Was macht der Syntaxbaum (evtl. nur kurz erwähnen, evtl. mit Architektur absprechen)?
   * Warum `boost::spirit`? _(evtl. zu Abhängigkeiten verschieben)_
 * _(evtl.)_ Abhängigkeiten:
   * Mit welchen Modulen kommuniziert der Core?
   * _(evtl. hier `boost::spirit`-Diskussion)_
* Plan für morgen: Jeder schreibt einen Draft (evtl. auf GitHUB veröffentlichen) für die Parser-Dokumentation, dann Vergleich und zuschicken