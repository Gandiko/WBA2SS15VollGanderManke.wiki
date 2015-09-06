#Der Arbeitsprozess

Im laufe des Projekts kam es zu einigen Schwierigkeiten, welche sich teilweise mithilfe der Tutoren und teilweise durch einfache Kommunikation lösen ließen. Hier werden jetzt nur diese Erwähnt, welche einen Signifikanten Zeitaufwand Inanspruchnahmen. Zudem wird hier erläutert, wie das Team an das Projekt herangegangen ist.  
   
##Kommunikation

Zu beginn der Veranstaltung gab es einige Probleme mit der Verständigung zwischen dem Team und den Tutoren.Dies fing bereits in der Aufgabenstellung an, bei der die Ziele bzw. Erwartungen nicht deutlich wurden. So wurden die Ersten Projektideen abgelehnt, ohne jedoch die Probleme der Idee genauer zu erläutern. Gegen Ende der Workshop-Phase klappte die Kommunikation dann besser, wodurch das Team sich dann auf das Projekt und dessen Ausarbeitung konzentrieren konnten.

##Kalender

Bei einem Verleihsystem stellt sich die Frage, wie man dem User veranschaulichen kann, wann ein Gerät(z.B eine Kamera) zur Verfügung steht und wann nicht. Dafür stellte das Team die Überlegung an einen Kalender zu erstellen, indem man farbig Markiert wann ein Gerät bereits verliehen ist.Dort stieß das Team auf das Problem, dass man in Redis nur String variablen abspeichern kann, was im Konflikt mit der Ursprungsidee stand, da dafür Integer Werte benötigt werden würden, bzw. Nach einigen Recherchen wurde dem Team bewusst das ein Kalender in den gewünschten Vorstellungen außerordentlich aufwendig und damit für den gegebenen Zeitraum zuviel wäre. Auch die Überlegung einen Boolschen Wert in den Code einzubauen, wurde durch die Einschränkung der Datentypen in Redis wieder verworfen.Somit wurden nach einer Ausweichmöglichkeit gesucht zu zeigen, dass ein Gerät nicht Verfügbar ist.Die Lösung war dem Verleiher drei Auswahlmöglichkeiten zu geben,welche je nach Auswahl auch farbig markiert werden.Zur Auswahl stehen:<br/>
<br/>
*1.Objekt zur Zeit Verfügbar*<br/>
*2.Objekt bereits gebucht*<br/>
*3.Objekt zurzeit nicht Verfügbar*<br/>
<br/>
Die Idee dahinter war dass der Dienstgeber die Möglichkeit hat, selbst zu entscheiden wann sein Equipment angeboten werden kann. Zu welchem Zeitpunkt es verliehen wird und ob es zu dem Gewünschten Zeitpunkt Verfügbar ist, wird per E-mail Verkehr selbstständig geregelt.

##Ressourcen

Ein weiterer wichtiger Punkt bestand darin die nötigen Ressourcen festzulegen. Diese änderten sich im laufe des Projekts stetig, da sich auch das Projekt veränderte. So standen zu Anfang vor allem Dienstleister wie Beispielsweise Kameramänner, Maskenbildner, Tontechniker uns. im Vordergrund, später dann eher Gegenstände. Bei diesem Prinzip ist das Team auch geblieben, wobei es sich auf 7 Ressourcen beschränkt hat, welche sind:<br/>
<br/>
*1.User*<br/>
*2.Verleih*<br/>
*3.Kamera*<br/>
*4.Objektive*<br/>
*5.Halterungen*<br/>
*6.Drohnen*<br/>
*7.Beleuchtung*<br/>
<br/>
Eine genauere Beschreibung der einzelnen Ressourcen findet man im Wiki über den Reiter "Ressourcen".



