# Wie erzeuge ich ein Binary von Livetest?

Um ein ausführbares Format zu erzeugen, wird ein Tool namens Box verwendet. Die Konfigurationsdatei 'box.json' wird im Hauptverzeichnis von LiveTest2 bereits mitgeliefert. Nach folgenden notwendigen Schritten befindet sich die ausführbare Datei innerhalb des Verzeichnisses bin/ unter dem Namen "livetest" :

1. Box herunterladen (http://box-project.org)
`curl -s http://box-project.org/installer.php | php`

2. Box im livetest2 Verzeichnis ausführen (eventuell muss das Schreiben auf .phar explizit erlaubt werden)
`php -d phar.readonly=false box.phar build -v`
