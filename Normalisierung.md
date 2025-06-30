# Normalisierung
 
**These:** 20% der Daten in Unternehmen werden in Excel verwaltet
 
## Was ist der Vorteil einer relationalen Datenbank gegenüber Excel? 

* Mit Lese- und Schreibrechten kann der Zugriff in Datenbanken gesteuert werden.

* Datenbanken können viel größere Datenmengen effizienter verwalten. Excel ist begrenzt und wird ggf. langsam.

* Bei gleichzeitiger Bearbeitung sind in Excel ggf. Sperrungen der Datei möglich.

* In Excel sind die Daten unter Umständen redundant. Datenbanken vermeiden Redundanz. Redundanz bedeutet, dass Daten mehrfach gespeichert werden      und sich dadurch evtl. widersprechen.

*In Datenbanken kann man verhindern, dass Daten (versehentlich) gelöscht werden, die an anderer Stelle noch benötigt werden
 
 
**Beispiel für Redundanz in Excel:**

```

| Vorname | Nachname | PLZ   | Ort    |

| Pit     | Kiff     | 46325 | Borken | 

| Till    | Muster   | 46327 | Borken |

```

In der Beispieltabelle widersprechen sich die Postleitzahlen. Es ist unklar, welche PLZ richtig ist. In Datenbanken werden Daten widerspruchsfrei gespeichert.
 
 
## Wie speichern wir Daten in einer Datenbank so ab, dass die Fehler oben vermieden werden?
 
### Beispiel CD - Sammlung
 
![image](https://github.com/user-attachments/assets/862d5882-2ae3-4cf4-a8db-0bf770a25e4d)
 
## Die Daten werden nun schrittweise für die Datenbank aufbereitet.

1. Die Daten werden in die erste Normalform (1NF) gebracht

2. Die Daten werden in die zweite Normalform (2NF) gebracht

3. Die Daten werden in die dritte Normalform (3NF) gebracht
 
Es gilt:

* Eine Tabelle ist in 3NF, wenn Sie die Forderungen der 3NF erfüllt und bereits in 2NF ist.

* Eine Tabelle ist in 2NF, wenn Sie die Forderungen der 2NF erfüllt und bereits in 1NF ist.

* "Zwiebelformat"
 
## Forderungen der 1NF nach Codd

* Werte in Zellen müssen atomar sein. D.h nicht weiter teilbar.

* Jede Zeile muss eindeutig identifizierbar sein. Das geschieht durch einen Primärschlüssel (primary key; pk)

* Keine Listen/ Tabellen/ Aufzählungen in einer Zelle. Keine mehrfach vorkommenden Spalten.
 
### Wir bringen die CD - Sammlung in Schritt 1 nach 1NF
<p>Problem 1: Die Liednamen werden hier aufgezählt</p>
<p>Lösung 1: Die Aufzählung wird aufgelöst, indem für jedes Lied eine weitere Zeile hinzugefügt wird.</p>
<p>Problem 2: Zeilen müssen eindeutig identifizierbar sein.</p>
<p>Lösung 2: Künstlername + CD - Titel + Liedname  werden zum zusammengesetzten pk.</p>
 
```

|** Künstlername **| Geburtsdatum | **CD - Titel** | Label | Landkürzel | Land      | **Liedname **     | Spieldauer |

| Santana          | 20.7.47      | Best of        | TCM   | Bra        | Brasilien | Black Magic Woman | 56:32      |

| Santana          | 20.7.47      | Best of        | TCM   | Bra        | Brasilien | Europa            | 56:32      |

| Santana          | 20.7.47      | Best of        | TCM   | Bra        | Brasilien | Aqua Marine       | 56:32      |

usw.

```
 
CD - Sammlung (_**Künstlername**_, Geburtsdatum,_** CD - Titel**_, Label, Landkürzel, Land,_** Liedname**_, Spieldauer)
 
## Forderungen der2NF nach Codd

* Die Tabelle muss bereits in 1NF sein

* Alle Nichtschlüssel - Attribute müssen vollständig abhängig vom Primärschlüssel der Tabelle sein.


### Wir bringen die CD-Sammlung in Schritt 2 nach 2NF
Für jedes Nichtschlüsselatribut wird die Frage gestellt: "Können Sie mir den Wert nennen, wenn ich nur eine Teil des zusammengesetzten 
Primärschlüssels gebe?"

Konkret: "Können Sie mir das Geburtstdatum nennen, wenn ich den Künstlername "Santana" gebe?
Antwort: "ja." Also hängt das Geburtsdatum nur vom Künstlernamen ab.
Wenn die Antwort "Ja." ist, dann wird jetzt das Nichtschlüsselatribut in einer neuen Tabelle verschoben.
Der Künstlername wird zum Primärschlüsselatribut der neuen Tabelle. Die Tabellen sehen jetzt so aus: 

CD - Sammlung (_**Künstlername**_, Geburtsdatum,_** CD - Titel**_, Label, Landkürzel, Land,_** Liedname**_, Spieldauer)

Künstler(_**Künstlername**_,Geburtsdatum)
KünstlerCD(_**Künstlername**, _** CD - Titel**_, Label)
 
 ##Forderungen der 3NF nach Codd

1. Tabelle muss bereits in 2NF sein
2. Es darf keine Abhängigkeiten zwischen Nichtschlüsselatributen geben.

Für jedes Nichtschlüsselatribut ist die Frage zu stellen: "Können Sie mir den Wert nennen wenn ich den Wert eines anderen Nichtschlüsselatributes 
gebe?
Konkret: "Können Sie mir das Land nennen, wenn ich Ihnen "DE" gebe?
...
3NF_CD - Sammlung (_**Künstlername**_, Geburtsdatum,_** CD - Titel**_, Label, Landkürzel, Land,_** Liedname**_, Spieldauer)

3NF_Künstler(_**Künstlername**_,Geburtsdatum)

KünstlerCD(_**Künstlername**, _** CD - Titel**_, Label, Spieldauer)
3NF_Land(_LandKürzel_, Land)
3NF_Label(_label_, Landkürzel)

Die Tabelle CD-Sammlung hat keine Nichtschlüsselatribute. Also ist die Tabelle automatisch in 3NF, sobald sie in 2NF ist.
Die Tabelle KÜsntler hat nur ein Nichtschlüsselatribut. Also ist die Tabelle automatisch in 3NF, sobald sie in 2NF ist.
Das LAnd ist abhängig vom Landkürzel. Konkret: Wenn ich "DE" gebe, dann ist die Antwort eindeutig "Deutschland".
Das abhängige Atribut wird nun ausgeschnitten und in eine neue TAbelle eingefügt.
Dasjenige Attribut, von dem das Abhängige abhängt, wird zum Schlüssel in der neuen Tabelle.



Bringe das Zeugniss schrittweise nach 3NF:

Vorgehen: Alle Attribute werden gesammelt:
...
Zeugniss()

















































































































































































































































































































































































































































































































...
