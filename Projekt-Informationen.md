# Was ist das Ziel unseres Projekts?

Das Ziel unseres Projekts ist es ein Bewertungssystem mit Hilfe eines
Raspberry-Pi und drei Amazon Dash-Buttons einzurichten.

Die Grundidee dabei ist, mit den drei Dash-Buttons die drei Bewertungseinheiten
"Gut", "Mittelmäßig" und "Schlecht" darstellt.
Der Raspberry-Pi hat die Aufgabe auf die Betätigung der Dash-Buttons
zu reagieren und dies als Zahlenwerte zu speichern, die dann auf einer Webseite
als Statistik dargestellt werden.

Hier für ist geplant, dass der Raspberry-Pi über ein eigenes WLAN-Netzwerk verfügen soll,
mit dem die drei Dash-Buttons verbunden sind.
Der Netzwerkverkehr wird dann von Raspberry-Pi mithilfe eines Python Scripts überwacht,
um so festzustellen welcher Dash-Button gedrück wurde.
Die Bewertungen werden dann gespeichert und auf einer Webseite als Statistik dargestellt.
Es soll sich jeder mit dem WLAN des Raspberry verbinden und so die Statistik abfragen können.
Es sollte möglich sein, dass sich jeder mit dem WLAN des Raspberry verbindet und so die Statistiken abfragen kann.  