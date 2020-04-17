In diesem Artikel möchte ich mir mal die DayZ:SA Datei messages.xml ansehen. Da damit ein Auto Start ohne Tools möglich ist.
Es handelt sich hierbei um eine XML-Datei. Somit kann man die sehr schön aufbauen und seiner Kreativität freien Lauf lassen. Diese kann aber nicht nur für Text hinweise verwendet werden. Durch den Shutdown Befehl kann man sehr schön ohne externe Tools einen Server Neustart veranlassen. Daher ist es eher ein internes RCON Tool als Messages. Den im Grunde machen rudimentäre RCON Tools exakt dasselbe und sind meist ähnlich aufgebaut.

## DayZ:SA – messages.xml – Der Aufbau der Datei
***

Die Datei beginnt mit dem sogenannten Header einer XML-Datei. Dieser ist immer gleich:
 
    <?xml version="1.0" encoding="UTF-8" standalone="yes"?>
    <messages>
 
Darauf folgen die eigentlichen Messages. Jede davon ist einzeln in einem <message> </message> eingeschlossen. Dies kann dann z.B. wie folgt aussehen:
 
    <message>  
	    <text>Hello world</text>
    </message>
 
Hat man alle Blöcke für seine Messages geschrieben, folgt nur noch der Footer der die Datei abschließt. Dieser ist immer:
 
    </messages>
 
Verwirrt? Macht nichts. Hier alles mal zusammen, wie diese XML-Datei in dem kurzen Beispiel aussieht:
 
    <?xml version="1.0" encoding="UTF-8" standalone="yes"?>
    <messages>
    	<message>  
    		<text>Hello world</text>
    	</message>
    </messages>
 
Ist doch ganz einfach. Dazu gibt es noch eine paar mögliche Eigenschaft, Befehle etc. welche den eigentlichen <text></text> erweitern und mehr Möglichkeiten bieten. Diese wollen wir uns mal ansehen:

## DayZ:SA – messages.xml – Mögliche Eigenschaften
***

### Delay

    <delay>X</delay>

X steht für eine Zahl von 0 bis unendlich. Dies ist die Verzögerung des Befehls um X Minuten. Wenn man keine Verzögerung möchte kann man es weglassen.
Repeat

    <repeat>0</repeat>

Der Wert ist 1 oder 0. Ist der Wert 1, wird die Message nach ausführen zurückgesetzt und erneut durchgeführt. Unendlich oft. Bei 0 kann die Eigenschaft weggelassen werden.
Deadline

    <deadline>X</deadline>

Ein Countdown der runter zählt. X kann von 1 bis unendlich sein. Dies sind Minuten. Nähert sich der Countdown 0 wird er bei bestimmten Meilensteinen / Punkten die Message aus dem Befehl anzeigen. Diese Zeitpunkte sind 90, 60, 45, 30, 20, 15, 10, 5, 2 & 1 (in Minuten vor dem Erreichen von 0)
Hinweis: Wird in manchen Anleitungen separat noch als <countdown> angegeben. Den Befehl scheint es aber nicht mehr zu geben.
On connect

    <onConnect>0</onConnect>

Der Wert ist 1 oder 0. Führt die Message aus, sobald der Spieler von der Lobby in das Spiel übergeht.
Hinweis 1: Man sollte das mit einem Delay kombinieren, da evtl. bei langsamem Rechner die Meldung bereits weg ist, bevor der Spieler ein Bild hat
Hinweis 2: Die Eigenschaft Deadline startet erst wenn onConnect erfüllt ist. Heißt das auf keinen Fall bei einem Server-Neustart-Countdown verwenden. 
Shutdown
    <shutdown>1</shutdown>
Der Wert ist 1 oder 0. Bei Ausführen der Message wird der Server heruntergefahren. Sollte in Verbindung mit Countdown verwendet werden.
Text

    <text>Freitext maximal 160 Zeichen</text>

Dies ist die eigentliche Meldung. Diese wird angezeigt sobald alle Bedingungen der Message erfüllt sind. Sollte nicht mehr als 160 Zeichen haben. Technisch geht mehr, hängt aber sonst im UI. Lieber dann mehrere Messages verwenden, die mit einem Delay erscheinen (oder so)

### DayZ:SA – messages.xml – Mögliche Variablen in der Eigenschaft Text
#name<br>
Dies ist der Servername aus der serverDZ.cfg
#port
Dies ist der Server Port. Ich weiß nicht wofür das genau verwendet werden sollte.
#tmin
Dies ist der Restwert der Eigenschaft Deadline. Wenn z.B. die Deadline bei 90 Minuten ihre Meldung bringt wird er hier 90 schreiben.
