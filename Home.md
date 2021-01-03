Der Einsatz des Microcomputers Raspberry in der primären und sekundären Bildung mit jüngeren Jugendlichen und Erwachsenen am Beispiel des Nachbaus der Hörhilfe "hearingaid-prototype". 

Alle Rechte liegen bei ihren Urhebern und Lizenzinhabern.

Englischsprachige Anleitung, Informationen, Lizenz-und Urheberrechte: https://github.com/m-r-s/hearingaid-prototype/wiki/Instructions


1.	Einrichtung Software Raspberry 3 B (SSH und wireless Funktion) Installationsroutine folgen, Angaben eingeben, über Putty mit Windows 10
        verbinden

2.	Mit dem Programm Nano (ansprechbar auch über Putty) die config-Datei bearbeiten (nachdem alle anderen Verfahren auf Grund von Rechte-
        Problemen gescheitert sind).
        Befehl: sudo nano /boot/config.txt 
Siehe: https://www.raspberry-pi-geek.de/ausgaben/rpg/2018/06/einfuehrung-in-den-texteditor-nano/
        frequency-scaling durch Hinzufügen am Ende mit force_turbo=1
Siehe: https://wiki.archlinux.org/index.php/CPU_frequency_scaling
        Vorhandene Audio-Funktion in config-Datei ausschalten: dtparam=audio=on, das on durch disable ersetzten.
        Wir wollen ja eine neue einbauen.

3.      Soundkarte Montieren