# Willkommen im OpenFestivalManager Wiki!

## Warum das ganze?
Wer kennt es nicht, man organisiert ein Fest, plant Helfer, Kellner und so weiter und dann plötzlich: Samstag, ein warmer Abend, richtig tolles Wetter und die Leute rennen einen nieder. Die Kellner kommen mit dem aufnehmen der Bestellungen nicht mehr hinterher, die Stände können die Flut nicht mehr organisieren, Bestellung gehen verloren, verspäten sich und die Leute werden unruhig. Die Kunden fragen die Kellner wie lange es noch dauert und erzeugen noch mehr Last. Damit beginnt die Abwärtsspirale. Die Kellner werden durch die enorm viele Arbeit schneller müde und irgendwann lässt auch die Konzentration und Geduld bei allen nach. Am Ende schafft man es dann doch irgendwie, aber alle sind müde, angefressen und keiner hat einen Überblick was da die letzten 4h eigentlich alles passiert ist. <br><br>
Damit soll endlich Schluss sein. Digitalisierung für alle! Schluss mit den verlorenen Bestellungen, dem unnötigen Abklappern aller Stationen zum Aufgeben der Bestellungen, Schluss mit dem Papierkrieg und der Zettelwirtschaft.


# Das System erklärt
In den nachfolgenden Absätzen erkläre ich wie das System funktioniert.

## Tische und Tischgruppen
Auf einem Fest dreht sich alles um den Tisch. Er ist zentraler Bestandteil. Jeder Tisch wird im System mit einer Kennung versehen, Sie besteht aus einem Buchstaben und einer aufsteigenden Zahl z.B. A10. Es ist zu empfehlen die Kennungen der Tische auf die echten Tische zu schreiben, damit sich der Service leichter tut. Tische werden zu Tischgruppen zusammengefasst, das erleichtert die Bedienung und Organisation. 

![System architecture](https://github.com/Chasbrot/OpenFestivalManager/blob/main/Example_Tables.png)

## Sitzungen
Die Sitzung ist der wichtigste Bestandteil des Bestellsystems. Eine Sitzung ist die abstrakte Darstellung von einer Gruppe Kunden die kommen, bestellen, essen, zahlen und gehen. All diese Punkte werden durch die Sitzung abgebildet. Auf einem Tisch kann immer nur eine Sitzung aktiv sein. In Ihr werden alle Informationen gebündelt und verwaltet. Erst wenn alle Bestellungen abgeschlossen und bezahlt wurden, kann eine Sitzung geschlossen werden. Sitzungen sind lose an eine Tisch gebunden und können daher anderen Tischen zugewiesen werden oder auch miteinander kombiniert werden.

## Bestellungen
Nachdem wir jetzt einen Tisch haben wo eine aktive Sitzung besteht, wollen die Kunden etwas bestellen. Eine Bestellung kapselt nicht nur ein Produkt sondern auch Metainformationen (Notizen, Extras) und den Zustand der Bestellung. 

## Produkt
Eine Bestellung kapselt immer ein einziges Produkt. Zur bessern Übersichtlichkeit werden gleiche Produkte automatisch gruppiert. Ein Produkt kann vier verschiedene Arten annehmen.

### Einfaches Produkt
Das einfache Produkt besteht nur aus einen Namen, Preis und einer zugewiesenen Station. <br>
Beispiel: Eine Brezel, Ein Stück Kuchen, eine Semmel etc.

### Produkt mit Zutaten
Für komplexere Produkte gibt es die Möglichkeit Zutaten zu definieren. Dabei sind nicht die "echten" Zutaten gemeint, sondern Optionen über die Eigenschaften eines Produktes die der Kunde bestimmen kann. <br>
Beispiel: 
- Pizza mit [ Käse, Schinken, Mais ]
- Portion Pommes mit [ Ketchup, Mayo ] 

### Variationen
Einige Produkte gibt es in verschiedenen Optionen, die der Kunde wählen kann, aber nicht für die Zubereitung relevant sind. Diese werden über Variationen dargestellt. Eine Variation ist dabei ein Zweig eines "Hauptproduktes" und wird über einen Zusatz ausgedrückt. Es kann einen anderen Preis haben, standardmäßig jedoch den selben. Dabei ist das Hauptprodukt nicht bestellbar.
Beispiel:
- Bier    3€
  - 0.3l  2.5€&nbsp;&nbsp;&nbsp;-> Bier, 0.3l 2.5€
  - 0.5l       &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  -> Bier, 0.5l 3€
- Wein    4€
  - ¼ weiß &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-> Wein, ¼ weiß
  - ⅛ weiß 3€    &nbsp; -> Wein, ⅛ weiß  3€
  - ¼ rot     &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;     -> Wein, ¼ rot
  - ⅛ rot 3€    &nbsp;&nbsp;&nbsp;&nbsp;   -> Wein, ⅛ rot  3€   

### Kategorien
Produkte können in Kategorien zusammengefasst werden. Dadurch werden sie in der Oberfläche Baumartig dargestellt und können von den Kellnern schneller gefunden werden. Alle Produkte ohne Kategorie werden automatisch Extras zugeordnet. Produkten können auch Prioritäten zugeordnet werden. Dadurch wird die normale Reihenfolge überschrieben, damit wichtige Produkte als erstes ganz oben stehen. <br>
Beispiel:
- Getränke
  - Anti
  - Alkohol
  - Kaffee
- Vorspeisen
  - Kalt
  - Warm
  - Salate
- Grill
- Extras

### Produktsperren
Ein Produkt kann während dem Betrieb aus verschiedenen Gründen gesperrt werden. Dadurch ist es für die Kellner entweder nicht bestellbar mit Warnhinweis (temporär nicht verfügbar/ nicht mehr verfügbar) oder verschwindet aus der Liste.

## Zustände und der Lebenszyklus
Sitzungen und Produkte haben immer einen Zustand und durchwandern einen Lebenszyklus während ihrer Existenz, sie immer nur nach vorne wandern und niemals zurück, dabei können sie jedoch Zustände überspringen. Bestellungen können zusätzlich jederzeit storniert werden.

Sitzungen:<br>
Erstellt -> Geschlossen

Bestellungen:
Erstellt --> In Zubereitung --> In Auslieferung --> Abgeschlossen

## Stationen
Eine Station ist ein Ort wo ein Produkt hergestellt oder für Kellner bereitgestellt wird. Dabei wird jedem Produkt zugewiesen ob es von einem Kellner abgeholt werden muss oder direkt von der Station der Abschluss der Bestellung erfolgt (Auslieferung durch Helfer/ Abholung des Kunden).
<br>
Beispiele: Schank, Küche, Grillstand, Pizza etc.

### To-Go
Das System kann nicht "To-Go" Speisen zum Mitnehmen als solche registrieren. Am Besten es wird per Notiz der Station mitgeteilt.

### Bestellen bei einer Station 
Manchmal möchten Kunden etwas direkt bei einer Station kaufen oder bestellen. Eine Station kann nur Bestellungen abarbeiten. Wenn dieser Fall gewünscht ist, sollte dieser Workaround genutzt werden.

1. Einen Kellner mit dem Namen der Station anlegen
2. Eine Tischgruppe mit dem Namen "Station" erstellen, nachdem alle anderen Tischgruppen erstellt wurden
3. Für jede Station einen Tisch mit dem Namen der Station in dieser Tischgruppe erstellen
4. Im Browser der Station ein zweites Tab öffnen und sich als dieser Kellner anmelden und den passenden Tisch auswählen
5. Bestellungen, welche direkt gezahlt werden, können über den Tisch der Station verarbeitet werden
6. Falls ein Kunde die Bestellung auf seinen Tisch wünscht, dann normal wie ein Kellner vorgegangen werden
7. Nach Schluss wird die Sitzung beendet und aus beiden Oberflächen abgemeldet

Jetzt werden alle Bestellungen ordentlich verarbeitet und werden auch korrekt in der Statistik ausgewertet.

# Administration
Über eine eigene Administratoroberfläche wird das System verwaltet. Auf der Startseite ist ein Dashbord mit aktuellen Daten (WIP). 

## Default Login
Solange kein Benutzer mit Administratorrolle erstellt worden ist, ist der Standardlogin admin:admin aktiv. Nach der ersten Anmeldung sofort ändern!

## Benutzer
Das System verwaltet drei verschiedene Benutzergruppen. Administratoren mit Vollzugriff, Kellner mit Zugriff auf das Bestellsystem und Stationsbenutzer. Mit einem Stationsbenutzer kann man sich nur bei einer Station anmelden. Dabei haben nur Administratoren einen kennwortgeschützten Zugang (ich weiß, Schande über mich) aber mit gutem Grund: Im aktuellen Zustand kann es unter Umständen zu Fehlern kommen die die Sitzung eines Kellners beenden, dadurch ist der Login einfacher.

## Statistiken
Das System erstellt automatisch detaillierte Statistiken über die Auslastung der Stationen und der Menge der verkauften Produkte.

## Detailansicht
Hier können einzelne Sitzungen und Bestellungen genauer angeschaut werden, für den Fall von Fehlern.

## Stammdaten
Hier werden die Stammdaten des Systems verwaltet. Nach der ersten Sitzung auf einem Tisch werden dieser und die zugewiesene Gruppe vor dem Löschen gesperrt. Nach der ersten Bestellung das Produkt und verwendete Zutaten/Variationen. Einzig Kategorien können immer gelöscht werden.

### Aktualisieren der Stammdaten im Betrieb / Test
Während des Testens sollte der Server mit dem Parameter --dev gestartet werden. Dadurch sind alle Cache Funktionen deaktiviert und Änderungen werden sofort angezeigt. Im laufenden Betrieb (ohne --dev) dauert es standardmäßig ca. 5min bis alle Änderungen an alle ausgeliefert wurden, da die Daten auf den Geräten für mehr Geschwindigkeit zwischengespeichert werden.

## Alarme (WIP)
Es gibt die Möglichkeit das Stationen oder das System Alarme aussendet. Diese werden entweder an die Stationsverantwortlichen, das öffentliche Dashboard oder die Kellner gesendet.
Beispiele: <br>
- Drohende Überlastung einer Station
- Station schließt/öffnet
- Dringend Helfer benötigt
- etc.

## Öffentliche Dashboard
Es gibt die Möglichkeit ein öffentliches Dashboard anzuzeigen. Es werden die aktuelle Auslastung sowie evtl. Alarme angezeigt.

## Datenbank
Die Datenbank wird als SQLite Datenbankdatei bereitgestellt. Alle Informationen sind darin enthalten. Es wird empfohlen vor dem Start und nach jedem Tag eine Sicherungskopie anzulegen. Wird die Datenbankdatei gelöscht oder beschädigt sind alle Informationen verloren.

