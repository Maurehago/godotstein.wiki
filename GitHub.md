Du möchtest einen Raum in Godotstein anmieten und einrichten? Kein Problem, Voraussetzung hierfür ist:
Eine Installation von Git nötig
https://git-scm.com/

und ein Konto bei GitHub.
Hier der nötige Workflow:

## Kopie von Burg Godotstein erstellen
* Bei GitHub anmelden
* Diesen Link aufrufen: [https://github.com/Maurehago/godotstein](https://github.com/Maurehago/godotstein)
* Links oben den Button Fork drücken. 

![](https://github.com/Maurehago/godotstein/blob/main/wiki/fork.png)

Das Projekt wird nun auf dein Konto übertragen und dort angezeigt
Über den grünen Button Code öffnet sich der folgende Dialog:

![](https://github.com/Maurehago/godotstein/blob/main/wiki/clone.png)

Dort findest du den Button mit dem Klemmbrett, diesen drückst du einmal damit der Link im Zwischenablage ist.

Danach wechselst du auf deinem Rechner, in das Verzeichnis in dem du dieses Projekt speichern möchtest.


Unter Windows kannst du mit der rechten Maustaste ein Dialogmenü öffnen aus dem du den Menüpunkt “Git Bash Here“ auswählst. Es öffnet sich ein Kommandozeileninterpreter.
Zu beachten ist, dass der Mauszeiger sich zu diesem Zeitpunkt im Explorer mit dem gewählten Verzeichnis befindet. Der Vorteil dieser Methode ist, der Kommandozeileninterpreter führt die folgenden Befehle in diesem Verzeichnis aus. Das aktuelle Verzeichnis wird im Kommandozeileninterpreter angezeigt.

Dort gibst du 

**git clone**

gefolgt von einem Freizeichen ein. Danach drückst du die rechte Maustaste und wählst aus dem Dialogmenü “Einfügen“ aus. Hierdurch sollte die Zeile um die URL ergänzt werden und du kannst den Befehl mit der Return-Taste ausführen. Die Tastenkombination [Strg] + [V] zum einfügen der Zwischenablage, funktioniert hier leider nicht!

Das Projekt wird nun in dein gewähltes Verzeichnis kopiert.

## Lokales Projekt versionieren
Das ganze hört sich schlimmer an, als es ist. Wenn du schon die Versionsverwaltungssoftware Git installieren musst, solltest du diese auch fleißig anwenden. Der Vorteil, du kannst jeder Zeit zu einer zuvor gespeicherten Version zurückkehren.

Im Projekt-Verzeichnis kannst du nun an deinem Raum Änderungen vornehmem. Ob es Möbel sind, welche du einfügst oder ob du Objekte mit Skripten versiehst ist dir überlassen.
Wann immer du eine Teilaufgabe erledigt hast, solltest du den aktuellen Sachstand, mit einer Aussagekräftigen Beschreibung sichern.

Hierzu wechselst du unter Windows im Explorer, in das Projektverzeichnis. Drückst wenn sich der Mauszeiger im Explorer befindet auf die rechte Maustaste und wählst den Menüpunkt “Git Bash Here“ aus. Der bekannte Kommandozeileninterpreter öffnet sich darauf hin. Kurze Kontrolle ob dort das richtige Verzeichnis ausgewählt ist.

In diesen gibst du folgende Zeilen ein:

**git add .[Return]**

Hierbei ist das Freizeichen zwischen add und dem Punkt wichtig!

**git commit -m “Aussagekräftige Beschreibung“ [Return]**

Fertig.

## Meine Lokalen Änderungen zurück nach GitHub
Wenn du deine Änderungen einen vorzeigbaren Abschluss erreicht hast, legst du wie zuvor beschrieben ein commit an.

Danach gibst du folgende Zeile ein:

**git push**

Dein Lokales Verzeichnis wird nun zurück in dein GitHub Konto geschrieben.

Melde dich nun bei GitHub an und wechsel dort in das Godotstein Projekt.

Zirka in der Mitte des Fensters findest du diesen unscheinbaren Button, welchen du betätigst.

Im darauf folgenden Dialogfenster solltest du noch eine kurze Beschreibung verfassen, was du in dem Projekt hinzugefügt hast.

Alles weitere muss der Administrator veranlassen.

## Deine Daten aktuell halten

Wenn Du deine Lokalen Daten aktualisieren möchtest, musst du die folgenden Zeilen eingeben:

**git remote add maure https://github.com/Maurehago/godotstein.git**

**git fetch maure**

**git merge maure/main**

**git push origin main**