Hallo zusammen,

ioBroker hat eine sehr gute Backup Command. Das kann mann über SSH Verbindung (zBs. mit Putty) in die Konsole starten.

Nach der SSH Verbindung:

	
Quellcode

 
* cd /opt/iobroker 
* sudo iobroker stop
* sudo iobroker backup
* sudo iobroker start
 

Die Datei wird in Verzeichnis"/opt/iobroker/backups" gespeichert mit folgende Dateiname-Format:
"[Datum]-[Uhrzeit]_backupiobroker.tar.gz"


Nach dem Backup die Datei auf dem PC ziehen oder in Netzwerk sichern.


Bei eine neue Installation von ioBroker die Datei wieder in das Backups Ordner kopieren und wieder einlesen:


	
Quellcode


* cd /opt/iobroker
* sudo md backups
* sudo cp /quellOrden/[Datum]-[Uhrzeit]_backupiobroker.tar.gz /opt/iobroker/backups
* sudo iobroker stop
* sudo iobroker restore 0 (dann wird der letzte Backup automatisch gewählt falls mehrere gesichert wurden)
* sudo iobroker start all
* sudo iobroker start
* sudo iobroker upload all 


In Backupdatei wird alles gesichert inkl. Scripts und VIS Visualisierungen außer gelogte Daten glaube ich.