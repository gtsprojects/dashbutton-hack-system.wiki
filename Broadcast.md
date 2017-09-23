### Was ist ein Broadcast?

Im allgemeinen bedeutet Broadcast soviel wie Sendung oder Übertragung, doch in einem Computernetzwerk
ist mit einem Broadcast die Versendung einens Datenpaketes gemein, das kein festesziel hat oder dessen
nicht eindeutig bekannt ist.
Daher wird bei einer Broadcast Übertagung das Datenpaket an alle Teilnehmer im Netzwerk versendet,
im gegensatz zum Unicas, wo das Ziel klar definiert ist und das Datenpakte auch nur an den Zielempfänger gesendet wird.

![Bild]()

Zum Beispiel

Links:  Unicast   Sender sendet an Empfänger

Rechts: Broadcast Sender sendet an alle

### Wofür verwenden wir den Broadcast in unserem Projekt?

In unserem Projekt verwenden wir den Broadcast nicht direkt, womit gemeint ist, das wir keinen eigenständig auslösen.
Doch er ist sehr hilfreich, da jedes mal wenn wir auf einen unserer drei Amazon Dash-Buttons drücken wird so
ein Broadcast ausgelöst in form eines ARP-Signals.
Der Vorteil den wir daraus ziehen ist, dass das Signal an alle Netzwerkteilnehmer versendet wird und somit auch von
allen Netzwerkteilnehmern gelesen werden kann, was es uns einfach macht es abzufangen, zu lesen und auszuwerten.