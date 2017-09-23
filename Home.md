# 1 Projekte an der GTS

# 2.1 Prototype 1

## Aufgabenstellung:

In einem Gespräch mit Frau Bihn ausgemacht, soll der Prototyp folgende Funktion
erfüllen können.

Der Prototype soll das ARP-Signal des Dash-Bottons abfangen können und anschließend
irgendeine Art von Ausgabe erzeugen.
Dafür haben wir einen Dash-Button und einen Raspberry-Pi, sowie ein Netzteil, ein WLAN-Stick und eine Micro-SD Karte von Frau Bihn erhalten.
Der Raspberry-Pi soll hierbei das ARP-Signal des Dash-Buttons abfangen und anschließen soll ein Python-Script eine beliebige Ausgabe in einem Google Spreadsheet erzeugen.

## Ausführung:

### Dash-Button einrichten

Damit wir den Dash-Button verwenden und das ARP-Signal auch abfangen können müssen wir ihn
mit dem Selben Netzwerk wie den Raspberry-Pi Verbinden.
Dafür mussten wir die Amazon-App für ein Smartphone herunterladen, Smartphone und 
Dash-Button mit Bluethouth Verbinden und Informationen wie Amazon-Acount, WLAN-Daten 
und was der Dash-Button bestelles soll angeben, wobei wir in unserem Projekt die Bestellfunktion einfach ignorieren, indem wir kein Produkt auswählen.

### Raspberry-Pi einrichten

Um den Raspberry-Pi verwenden zu können haben wir das Betriebssystem Resbian auf ihm Installiert und grundliegende Einstellungen vorgenommen, wie eine WLAN Verbinung aufbauen, ein Passwort festlegen und den Rometezugriff freigeben.
Des Weiteren haben wir Scapy(ein maniulations Tool für Netzwerke) installiert, um das ARP-Signal abfangen zu können und die Google-Python-Client-API, um über ein Python-Script auf das Google Spreadsheet zugreiffen zu können.

### Python-Script

Nachdem wir alles eingerichtet haben und somit den größten Teil der Arbeit erledigt haben
konnten wir mit dem Programmieren anfangen.
Der erste Schritt war, dass wir ein Programm geschrieben haben, um die MAC-Adressen des Dash-Buttons herrauszufinden.
Im nächsten Schritt haben wir dann eine Abfrage erstellt, die Überprüft oder die MAC-Adresse
eines ARP-Signals mit der des Dash-Button  übereinstimmt und wenn es so ist wird in der Spalte A
der Google Spreadsheets die Zeichen folge "hi" hinzgefügt.

# 3. Technische Informationen

In diesem Bereich wird zu all unserer Hardware und Software Hintergrundinformationen angegeben und eine Beschreibung wofür wir diese Komponenten spezifisch in unserem Projekt Verwenden, um verständlich zumachen, wie die Komponenten miteinander arbeiten und was tatsächlich in unserem Projekt passiert.

## 3.1 MAC-Adresse

### Was ist eine MAC-Adresse?

Die MAC-Adresse oder ausgeschrieben die Media-Access-Control-Adreese,auch unter dem Begriff Physikalische 
Adresse bekannt, ist eine einmalige Adresse und dient zur eindeutigen Identifikation eines Geräts in einem Netzwerk.
Jedes Netzwerk fähiges Gerät, also jedes Gerät das sich mit dem Internet verbinden kann, wie zum Beispiel
Router, Smartphone, SmartTV, Netzwerkkarten, WLAN USB-Sticks usw. erhält von Fabrik aus diese einmalige Adresse,
die im Normalfall nicht änderbar ist und fest in einem Gerät verankert ist.

### Wofür verwenden wir die MAC-Adresse in unserem Projekt?

In unserem Projekt stehen wir vor der Problemstellung, dass wir ein Bewertungssystem entwickeln wollen
das als Eingabe drei Amazon Dash-Buttons hat für die drei Bewertungen zufrieden, mittel und unzufrieden
und wir die drei Dash-Buttons auseinander halten können müssen.
Hier kommt die MAC-Adresse ins Spiel, da wir wissen, dass die MAC-Adresse eindeutig ist und wir die Adressen der
Dash-Button kennen können wir sie so voneinander unterscheiden.

Zum Beispiel wir haben drei Dash-Button, mit den folgenden Informationen:

![](http://www.bilder-upload.eu/upload/eb7c2d-1506164053.png)

Dann wissen wir wenn der Knopf mit der Adresse 00-17-ab-be-28-1c gedrückt wurde,
das wir eine zufriedene Bewertung mehr haben.

## 3.2 Broadcast

### Was ist ein Broadcast?

Im allgemeinen bedeutet Broadcast soviel wie Sendung oder Übertragung, doch in einem Computernetzwerk
ist mit einem Broadcast die Versendung einens Datenpaketes gemein, das kein festesziel hat oder dessen
nicht eindeutig bekannt ist.
Daher wird bei einer Broadcast Übertagung das Datenpaket an alle Teilnehmer im Netzwerk versendet,
im gegensatz zum Unicas, wo das Ziel klar definiert ist und das Datenpakte auch nur an den Zielempfänger gesendet wird.

![Bild]()

Links:  Unicast   Sender sendet an Empfänger

Rechts: Broadcast Sender sendet an alle

### Wofür verwenden wir den Broadcast in unserem Projekt?

In unserem Projekt verwenden wir den Broadcast nicht direkt, womit gemeint ist, das wir keinen eigenständig auslösen.
Doch er ist sehr hilfreich, da jedes mal wenn wir auf einen unserer drei Amazon Dash-Buttons drücken wird so
ein Broadcast ausgelöst in form eines ARP-Signals.
Der Vorteil den wir daraus ziehen ist, dass das Signal an alle Netzwerkteilnehmer versendet wird und somit auch von
allen Netzwerkteilnehmern gelesen werden kann, was es uns einfach macht es abzufangen, zu lesen und auszuwerten.