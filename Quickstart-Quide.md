# Voraussetzungen

1. Ein Laptop, PC, Raspberry Pi oder ähnliches wo die aktuelle Version des OpenFestivalManager läuft<br>
[Latest Releases](https://github.com/Chasbrot/OpenFestivalManager/releases)<br>
2. Ein stabiles WLAN, dass das gesamte Gelände abdeckt 
3. Tablets oder Laptops für alle Benutzer mit einem kompatiblen Browser installiert
4. Die Startseite ist auf allen Geräten erreichbar

# Erster Start
Für den ersten Start und die Konfiguration wird empfohlen mit dem Parameter --dev zu starten, weil dann die Caches deaktiviert werden.
## Anmelden als Admin
Das Standardpasswort ist admin:admin, nach dem Anmelden sollte unter "Konfiguration->Benutzer" ein neuer Benutzer mit der Adminrolle angelegt werden. Danach abmelden und als der neue Admin anmelden.

# Einrichten des Systems
## Benutzererstellung
Die Konten für das Personal können auf zwei Arten angelegt werden. Entweder manuell als Admin über "Konfiguration->Benutzer" oder über die Globale Registrierung als Self-Service für die Leute. Bei der zweiten Art wird auf der Startseite ein Punkt aktiviert, wo sich die Kellner selbst registrieren können.

## Tischgruppen und Tische
Unter "Stammdaten -> Tische" werden die Tische eingetragen. Tische sollten logisch zu Tischgruppen zusammengefasst werden. Details in der Dokumentation. 

## Stationen
Unter "Stammdaten -> Organisation" werden nun die Stationen eingetragen.

## Produkte
Unter "Stammdaten -> Produkte" können jetzt Produkte angelegt werden. Als Minimum müssen nur die Basisdaten eines Produktes angegeben werden.
1. Name
2. Preis
3. Station (Wer produziert?)

Für kompliziertere Produktarten bitte in der Dokumentation zur Erklärung nachschlagen.

# Erster Test
## Anmelden als Kellner
Jetzt kann man sich als Kellner anmelden, eine neue Sitzung auf einem Tisch erstellen und das Produkt bestellen. In der Stationsoberfläche sollte es kurz darauf aufscheinen.

Herzlichen Glückwunsch! Ich hoffe es geht, falls nicht bitte nachschlagen oder bei einer Fehlermeldung ein [Github Issue](https://github.com/Chasbrot/OpenFestivalManager/issues) aufmachen.

