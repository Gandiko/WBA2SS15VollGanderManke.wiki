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

Ein weiterer wichtiger Punkt bestand darin die nötigen Ressourcen festzulegen. Diese änderten sich im laufe des Projekts stetig, da sich auch das Projekt veränderte. So standen zu Anfang vor allem Dienstleister wie Beispielsweise Kameramänner, Maskenbildner, Tontechniker uns. im Vordergrund, später dann eher Gegenstände. Bei diesem Prinzip ist das Team auch geblieben, wobei es sich auf 6 Ressourcen beschränkt hat, welche sind:<br/>
<br/>
*1.User*<br/>
*3.Kamera*<br/>
*4.Objektive*<br/>
*5.Halterungen*<br/>
*6.Drohnen*<br/>
*7.Beleuchtung*<br/>
<br/>
Eine genauere Beschreibung der einzelnen Ressourcen findet man im Wiki über den Reiter "Ressourcen".

##Das Design

Dem Team war es wichtig ein Webdesign zu erstellen, welches möglichst selbsterklärend ist und übersichtlich. Dafür wurden sich andere Webpages angesehen und überlegt welche Vor- und Nachteile es bei den einzelnen Seiten gab. Das Ergebnis wurde dann versucht in das Designe des Verleihsystems mit einfließen zu lassen. So war man sich einig, dass zwar jeder auf das Profil zugreifen darf und auch ein Rating abgeben darf, aber ausschlaggebende Veränderungen nur von dem Nutzer selber und auch erst nach dem Einloggen vornehmen kann. Weiterhin wurde überlegt, inwiefern das Equipment präsentiert werden soll. Die Erste Überlegung war, dass man über das Profil von einem User auf das zugehörige Equipment kommt. Dies wurde dann aber wieder verworfen, da es fernab der Realität ist und zudem nicht Logisch. Wenn eine Person nur ein bestimmtes Objekt wie z.B eine Kamera braucht, wäre es nicht Sinnvoll von einem Profil zum nächsten zu gehen, in der Hoffnung das der User eine Kamera verleiht.Somit verständigte das Team sich darauf auf der Home-Seite für jedes mögliche Equipment einen Reiter zu erstellen, der nach dem Aktivieren dann eine Liste aller Gegenstände dieser Art ausgibt. Hat man sich für ein Equipment wie Beispielsweise eine Kamera entschieden, kann der User ganz einfach daraufklicken und wird auf die Profilseite des Verleihers weitergeleitet. Dort kann sich der Interessent dann per E-mail an den Verleiher wenden und die Einzelheiten zu klären. Die E-mail kann bereits im Browser verfasst werden, indem der User auf den dafür vorgesehenen Butten auf der Profilseite klickt.  

##Das Ratingsystem  

Wie bereits erwähnt wurden sich einige Webpages für Research zwecke angesehen. Bei diesem Prozess entstand die Idee ein Rating System anzulegen. Das soll dazu dienen um das Equipment zu bewerten. Das Team stellte die Überlegung an, dass wenn man einen Gegenstand kaufen/leihen möchte, gerne mehr über den Zustand erfahren würde und zwar am Besten von Personen, die dieses bereits genutzt haben. Vorgesehen war es ursprünglich, dass der User alle Rezessionen angezeigt bekommt, die über ein bestimmtest Equipment verfasst wurde. Um dies zu verwirklichen, wurde zunächst eine eigene Ressource Verleih angelegt um darüber dann eine Schnittstelle für die Rezessionen und die User zu schaffen.Leider kam es da zu Probleme die das Team nicht gelöst bekommen hat. So haben Sie einen neuen Ansatz gesucht. Dieser bestand darin, dass die Ressource wieder entfernt wurde und nun nur noch die zu letzt gegebene Rezession angezeigt wird.        

[Home](https://github.com/Gandiko/WBA2SS15VollGanderManke/wiki)<br/>