Datum: 28.04.2016 --- 12:00 - 14:00 Uhr

Raum: 01.08.022B

Anwesend: [@sabrie28](https://github.com/sabrie28), [@FelixOpolka](https://github.com/FelixOpolka), [@janschopohl](https://github.com/janschopohl), [@ERA-Andi](https://github.com/ERA-Andi)


Besprechung der grundlegenden Anforderungen an die GUI und die entsprechenden Schnittstellen und deren Umsetzungsstrategie.

##Features:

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

##Daten vom Core:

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