# Willkommen im OpenFestivalManager wiki!
Hier versuche den Einstieg zu erleichtern. Ich weiß, dass ich nicht zeichnen kann, aber ich hoffe, man versteht, worum es geht.

# Das System erklärt
In den nachfolgenden Absätzen erkläre ich wie das System funktioniert.

## Tische und Tischgruppen
Auf einem Fest dreht sich alles um den Tisch. Er ist zentraler Bestandteil. Jeder Tisch wird im System mit einer Kennung versehen, Sie besteht aus einem Buchstaben und einer aufsteigenden Zahl z.B. A10. Es ist zu empfehlen die Kennungen der Tische auf die echten Tische zu schreiben, damit sich der Service leichter tut. Tische werden zu Tischgruppen zusammengefasst, das erleichtert die Bedienung und Organisation. 

![System architecture](https://github.com/Chasbrot/OpenFestivalManager/blob/main/Example_Tables.png)

## Sitzungen
Die Sitzung ist der wichtigste Bestandteil des Bestellsystems. Eine Sitzung ist die abstrakte Darstellung von einer Gruppe Kunden die kommen, bestellen, essen, zahlen und gehen. All diese Punkte werden durch die Sitzung abgebildet. Auf einem Tisch kann immer nur eine Sitzung aktiv sein. In Ihr werden alle Informationen gebündelt und verwaltet. Erst wenn alle Bestellungen abgeschlossen und bezahlt wurden, kann eine Sitzung geschlossen werden. Sitzungen sind lose an eine Tisch gebunden und können daher anderen Tischen zugewiesen werden oder auch miteinander kombiniert werden.

## Bestellungen, Zustände und der Lebenszyklus
Nachdem wir jetzt einen Tisch haben wo eine aktive Sitzung besteht, wollen die Kunden etwas bestellen. Eine Bestellung kapselt nicht nur ein Produkt sondern auch Metainformationen (Notizen, Extras) und den Zustand der Bestellung. 

## Produkt, Zutat, Variation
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
  - 0.3l  2.5€   -> Bier, 0.3l 2.5€
  - 0.5l         -> Bier, 0.5l 3€
- Wein    4€
  - ¼ weiß-> Wein, ¼ weiß
  - ⅛ weiß 3€      -> Wein, ⅛ weiß  3€
  - ¼ rot          -> Wein, ¼ rot
  - ⅛ rot 3€       -> Wein, ⅛ rot  3€      

## Stations

# Administration

## Users

## Statistics

## Detailed Views

## Alerts (WIP)


