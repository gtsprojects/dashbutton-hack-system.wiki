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

[Abbildung 1](http://www.bilder-upload.eu/upload/eb7c2d-1506164053.png)

Dann wissen wir wenn der Knopf mit der Adresse 00-17-ab-be-28-1c gedrückt wurde,
das wir eine zufriedene Bewertung mehr haben.