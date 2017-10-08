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
Dafür mussten wir die Amazon-App für ein Smartphone herunterladen, und 
den Dash-Button mit Bluetooth Verbinden um Informationen wie Amazon-Acount, WLAN-Daten 
und was der Dash-Button bestellen soll angeben, wobei wir in unserem Projekt die Bestellfunktion einfach ignorieren, indem wir kein Produkt auswählen.

Um einen Dash-Button einzurichten muss man folgende Schritte befolgen.

Um einen Dash-Button einzurichten muss man folgende Schritte befolgen.

1. WLAN und Bluetooth auf dem Smartphone aktivieren.
2. Amazon App Öffnen 
3. Sich mit einem Amazon-Konto anmelden.
4. Anschließend muss man auf das „Menü“ Symbol klicken und dann „Mein Konto“ Auswählen,
    wo sie dann unter „Dash-Geräte“ die Option „Neues Gerät einrichten“ auswählen.
5. Anschließend wird man dazu aufgefordert den Dash-Button gedrückt zu halten, bis es blau 
    Aufleuchtet, woraufhin man auf Verbinden drücken soll.
6. Nachdem die Verbindung mit dem Dash-Button aufgebaut wurden wird man dazu aufgefordert        
    die WLAN-Daten einzugeben, damit sich der Dash-Button mit dem WLAN verbinden kann.
7. Nach dem erfolgreichen einrichten der Verbindung soll man nun ein Produkt auswählen, dass bei
    Betätigung bestellt werden soll. An diesem Punkt kann man, wenn man kein Produkt bestellen
    will den Vorgang einfach abbrechen.



### Raspberry-Pi einrichten

Um den Raspberry-Pi verwenden zu können haben wir das Betriebssystem Resbian auf ihm Installiert und grundliegende Einstellungen vorgenommen, wie eine WLAN Verbinung aufbauen, ein Passwort festlegen und den Rometezugriff freigeben.
Des Weiteren haben wir Scapy(ein maniulations Tool für Netzwerke) installiert, um das ARP-Signal abfangen zu können und die Google-Python-Client-API, um über ein Python-Script auf das Google Spreadsheet zugreiffen zu können.


Um Raspbian zu installieren sind wir folgenden Schritte gefolgt.

1. Als ersten Schritt haben wir Raspbian von der offiziellen Webseite heruntergeladen, die
   ZIP-Datei entpackt und die IMG-Datei auf eine Micro SD-Karte geschrieben.
2. Damit wir keinen Bildschirm, Maus, Tastatur oder sonstige Hardware an dem Raspberry-Pi 
   anschließen müssen, haben wir eine Datei mit dem Namen „ssh“ erstellt, die keine Dateiendung,
   wie zum Beispiel „.txt“ trägt, und sie dann in die Boot-Partition auf der Micro SD-Karte kopiert.
   Somit können wir nun über Remotedesktopverbindung mit dem Raspberry-Pi verbinden und ihn
   von unserem Computer aus bedienen.
3. Nachdem wir die Micro SD-Karte soweit fertiggestellt haben, fügen wir sie in dem Raspberry-Pi
   ein, und schließen ihn anschließen an.
4. Nachdem der Raspberry-Pi alle Vorbereitungen abgeschlossen hat haben wir das Terminal
   Geöffnet und den Befehl „sudo raspi-config“ eingegeben, woraufhin sich ein
   Konfigurationsfenster öffnet.
   In diesem wählen wir als erstes die Option „Expand Filesystem“ aus, die es dem Raspberry-Pi
   ermöglicht den ganzen Speicher auf der Micro SD-Karte zu verwänden. 
5. Als letzten Schritt haben wir dann noch unter dem Punkt „Optionen“ und anschließen unter 
   „Change Locale“ und „Change Timezone“ die Sprache und die Zeit angepasst.

Damit das ganze Projekt funktioniert, haben wie den Raspberry-Pi mit dem WLAN verbunden,
mit dem auch die Dash-Buttons verbunden sind, indem wir wie folgen vorgegangen sind.


Nach dem wir „sudo nano /etc/network/interfaces“ in das Terminal eingegeben haben, öffnet sich
eine Datei, in der wir WLAN-Einstellungen vornehmen können.
Dies machen wir, indem wir folgende Zeilen zu dieser Datei hinzufügen.

```
allow-hotplug wlan0
iface wlan0 inet manual
wpa-ssid "WLAN-NAME"
wpa-psk "WLAN-PASSWORT"
```

Hierbei wird für den „WLAN-NAME“ der SSID des WLANs eingegeben, und für
„WLAN-PASSWORT“ das Passwort zu unserem WLAN, dabei ist zu beachten, dass die
Hochkommata um den SSID und Passwort erhalten bleiben.
Damit das ganze funktioniert, muss man mit den Befehlen „sudo ifdown wlan0“ und 
„sudo ifup wlan0“ das Netzwerkinterface neustarten.


Nun brauchen wir um das Einrichten abzuschließen nur noch Scapy.
Hierzu müssen wir Virtualenv installieren, und damit ein Virtual Environment erstellen.
Zusätzlich muss man noch ein paar Abhängigkeiten herunterlanden und selbstverständlich
das eigentliche Programmpacket „Scpay“ installieren.
Dafür werden diese Befehle Gebraucht.

```
sudo pip install virtualenv
virtualenv scrapyenv
source scrapyenv/bin/activate
apt-get update
apt-get upgrade
apt-get install libffi-dev
apt-get install libxml2-dev
apt-get install libxslt1-dev
apt-get install libssl-dev
apt-get install python-dev
sudo pip install scrapy
pip -vvvv install --upgrade pyOpenSSL
```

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

![Bild]()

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

## 3.4 Amazon Dash-Button

### Was ist ein Amazon Dash-Button?

Der Amazon Dash Button wurde am 31. März 2015 erstmals vom US-Konzern Amazon in der Öffentlichkeit vorgestellt. Es handelt sich um einen kleinen Knopf aus Plastik, mit dem es dem Benutzer möglich ist, Artikel über die Amazon-Website direkt zu bestellen, ohne sich über die Amazon-App bzw. über das Internet einzuloggen. Ermöglich wird diese Funktion zum einen damit, dass sich der Knopf mit einem bestimmten Artikel (zB Waschpulver, etc.) programmieren lässt. Drückt man nun auf den Knopf wird dies über ein W-LAN Netzwerk registriert und der Artikel wird direkt in den Amazon-Warenkorb des Benutzers gelegt und direkt bestellt. Optional kann man sich auch eine Sicherheitsabfrage auf sein Smartphone senden lassen, um aus Versehen getätigte Bestellungen zu stornieren. Der Knopf kostet 4,99€ und ist nur in Verbindung mit einer bestimmten Marke (zB Ariel) zu kaufen. Über den Amazon-Account des Users lässt sich dann ein bestimmtes Produkt dieser Firma (zB eine bestimmte Menge eines Waschmittels) auf den Dash Button „draufschreiben“, welches dann per Knopfdruck bestellt werden kann. Der Dash Button lässt sich per wiederverwendbarer Klebefläche und auch mit einem Harken an verschiedene Oberflächen befestigen. Idealerweise direkt bei dem Produkt, welches man mit dem Button nachbestellen möchte. Sinn des Dash Buttons ist es, häufig verwendete Produkte wie Waschmittel, Tierfutter, Hygieneprodukte und ähnliches direkt nachbestellen kann, sobald man merkt, dass das aktuelle Produkt zur Neige geht. Ziel ist es, dass diese Produkte nie ausgehen und dass das Nachbestellen so einfach und so schnell wie möglich ist. Aktuell ist der Amazon Dash Button für Amazon Prime Kunden exklusiv, ob sich daran noch etwas ändern wird ist noch nicht bekannt. In Verbindung mit dem von Amazon angestrebten Drohnen-Lieferservice von bestellten Artikeln, könnte der Dash Button auf langfristige Hinsicht das Einkaufsverhalten der Bevölkerung maßgeblich beeinflussen. Noch kämpft er jedoch mit Kinderkrankheiten wie einer komplizierten Konfiguration, Übertragungsfehlern und Probleme mit der Verbindung mit dem Netzwerk. Außerdem kann man keine eigenen Artikel auf den Dash Button spielen, sondern nur die von Amazon vorgegebenen verwenden. Trotzdem ist es schon einigen Hobby-Tüftlern gelungen, den Dash Button für ihre Zwecke zu missbrauchen um zum Beispiel Pizza zu bestellen, ein Taxi zu rufen oder ihn als Eingabegerät für eigene Programme zu nutzen.