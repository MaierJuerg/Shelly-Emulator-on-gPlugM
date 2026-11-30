## Motivation
Damit Batterien sinnvoll bertrieben werden können im Zusammspiel mit Panels und Wechselrichter, muss der aktuelle Stromsaldo berücksichtigt werden.
Der online Stromsaldo kann mit unterschiedlichen Geräten bereitgestellt werden.
Ein weit verbreitetes Messgerät ist der Shelly Pro 3EM. </br></br>
Zumindest meine Marstek Venus E Batterie kann den Shelly verwenden, um zwischen Laden und Entladen zu entscheiden.
Bei mir funktioniert das auch mit HomeAssistant und der OmniBattery Integration.</br></br>
Ein Nachteil des Shelly ist, dass er im Anschlusskasten ergänzt werden muss, d.h. es braucht einen Elektriker für den 
Einbau und verursacht nebst den Gerätekosten auch Kosten für Anfahrt und Arbeitszeit.
</br></br>
In meinem Fall steht eine Alternative zur Verfügung.
Das EW ergänzt auf Verlangen den SmartMeter mit einer P1 Schnittstelle. Das war für mich kostenlos, muss aber nicht so sein bei euch.
An diese P1 Schnittstelle kann man ein gPlugM Gerät einfach einstecken - also ohne externe Hilfe.
</br></br>
Den gPlugM habe ich durch ein Berry-Script so erweitert, dass er vom Batterie-Management-System als Shelly Pro 3EM akzeptiert wird.

## Anleitung zur Installation
- Der gPlugM benutzt Tasmota als Firmware in einer Version, die auch Dateien verwalten und Berry Skripte ausführen kann.
- Zur Installation muss die IP-Adresse des gPlugM bekannt sein. Er sollte im Router als Device "gPlugM" sichtbar sein.
- Mit dem Browser nun diese Adresse öffnen (http://xxx.xxx.xxx.xxx) -> mit https: geht das nicht!
- Es wird die Übersichtsseite des gPlugM angezeigt, ganz unten auf der Seite sind die weiterführenden Buttons aufgeführt.
- Die Installation erfolgt über die Werkzeuge.
- Werkzeuge/Dateisystem verwalten/Neue Datei erstellen
- Der Name muss autoexec.be sein.
- In den Code-Bereich den Scriptcode pasten und Speichern. 
- In Dateisystem verwalten hat es rechts neben dem datei-namen eine Flamme (script löschen) und ein (sehr kleines) Editier-Symbol.
- Hat alles geklappt, braucht ihr das aber nicht.
- Damit das autoexec.be aktiviert wird, braucht es einen Neustart.
- In der Marstek-App den Shelly Pro 3EM auswählen. Es sollte eine Verlaufsgrafik des Stromsaldos zu sehen sein.
