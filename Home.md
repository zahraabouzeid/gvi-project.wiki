Thema: SQL und Datenbankmodellierung

Teammitglieder: Zahra, Masuma, Rebecca, Amélie, Dominik, Sascha

Technische Entscheidungen:
Gamemaker vs Unity vs Godot


Projektauftrag

Das Spiel 
• Eine Spielfigur wird von einem Spieler gesteuert und besucht verschiedene Orte (Räume/Höhlen usw.) in 
einem Spielplan.  
• Das Spiel deckt die zu lernenden Themenbereiche der IHK Abschlussprüfung ab. 
o Die kreative Gestaltung der "Orte" (Themenbereiche) und die Art der Navigation zwischen ihnen 
bleibt jedem Team überlassen.  
o Das Spiel kann nur mit Erfolg beendet werden, wenn eine Mindestanzahl an "Punkten" in jedem 
Themenbereich gesammelt wurde.  
o Wie diese "Punkte" ausgestaltet werden (Schätze, Herzen, Tiere …) bleibt der Kreativität des 
Teams überlassen.  
o Wie das erfolgreiche Ende des Spiels gestaltet wird (z.B. "den Ausgang finden"), bleibt der 
Kreativität des Teams überlassen. 
• Es soll "Belohnungen" für eine bestimmte Güte-Stufen der Aufgabenbewältigung (z.B. Bronze-, Silber- 
und Gold-Medaillen) geben.  
• Spielstände müssen gespeichert und wieder geladen werden können. 
• Jedes Team erstellt mindestens 40 Fragen, welche automatisch auswertbar sind, zu einem "ausgelosten 
Themenbereich". (Tauschen des Themenbereichs mit einem anderen Team ist erlaubt.) 
Die Datenbank 
Die relationale Datenbank für die Fragen wird durch das Team "Daten- und Prozessanalyse" gestaltet.  
• Die Fragensammlung eines jeden Teams wird dem Datenbank-Team übergeben, welches die Fragen in ihre 
Datenbank einpflegt.  
• Jede Frage oder Aufgabe ist entweder eine Multiple-Choice Frage, eine Wahr/Falsch Frage oder ein 
Lückentext.  
o Jede Frage/Aufgabe hat einen "Anfangs-Text", optional ein Bild und eine Ende-Text. Der Ende
Text kann eine Frage oder eine Handlungsanweisung oder ein Abschlusstext (siehe 
Lückentextbeschreibung) sein.  
o Multiple-Choice-Fragen: 
▪ Die Antworten einer Multiple-Choice-Frage bestehen aus einem Text und einer Anzahl 
Punkten. Die Punkte können positiv, 0 (für Antworten, die neutral in der Bewertung sein 
sollen) oder negativ (zu bestrafende falsche Antwort) sein. 
▪ Richtige Multiple-Choice Fragen müssen mindestens vier Antworten haben. 
▪ Multiple-Choice-Fragen können entweder nur eine Antwort oder Mehrfachauswahl 
erlauben. 
o Der Multiple-Choice-Fragenaufbau kann auch für Wahr/Falsch-Fragen verwendet werden, wobei 
es dann nur zwei Antworten gibt – wahr oder falsch. 
o Eine Lückentext-Aufgabe kann aus mehreren "Multiple-Choice-Fragen", die nur eine Antwort 
erlauben, zusammengesetzt werden. Dabei können die Multiple-Choice-Antworten in einem Drop
Down-Menü angeboten werden und der "Ende-Text" der Frage, statt für eine Frage oder 
Handlungsanweisung, für den Text, der nach dem Drop-Down-Feld angezeigt wird, verwendet 
werden. 
• Spätestens am Anfang des zweiten Sprints wird die Struktur der Datenbank veröffentlicht. 
• Spätestens am Anfang des dritten Sprints wird die erste, mit ein paar Fragen gefüllte, Version der 
Datenbank verteilt.  
• Spätestens am Ende des Projekts wird diese Version mit der vollständigen gefüllten Datenbank ausgetauscht.