Bei der Entwicklung von LiveTest2 standen effiziente Schnittstellen und die Produktivität der Anwender im Mittelpunkt. Eine Anbindung an den Continuous Integration Server [Atlassian Bamboo](http://www.atlassian.com/software/bamboo/overview) ist daher sehr einfach möglich.

# Ant-Skript erstellen

Die Steuerung von LiveTest2 kann z.B. über das Werkzeug [Ant](http://ant.apache.org/) erfolgen, welches sowohl für einfache als auch komplexere Anwendungsfälle geeignet ist. Eine minimale Ant-Konfiguration enthält den Aufruf der LiveTest2-Anwendung unter Angabe der Konfigurations- und Testsuitedatei sowie je einen Namen für das Ant-Projekt und das Ant-Ziel. Eine Ant-Konfiguration kann z.B. wie folgt aussehen:

`<project name="meinLiveTestProjekt">`<br>
 &nbsp;`<target name="liveTest">`<br>
 &nbsp; &nbsp;`<exec dir="${basedir}" executable="<ANWENDUNGSPFAD>/bin/livetest">`<br>
 &nbsp; &nbsp; &nbsp;`<arg line="run"/>`<br>
 &nbsp; &nbsp; &nbsp;`<arg line="meineTestsuite.yml"/>`<br>
 &nbsp; &nbsp; &nbsp;`<arg line="meineKonfiguration.yml"/>`<br>
 &nbsp; &nbsp;`</exec>`<br>
 &nbsp;`</target>`<br>
`</project>`

Anschließend wird das Skript im Repository (z.B. Git, SVN oder CVS) der zu testenden Anwendung abgelegt, z.B. in einem Ordner "Build" im Hauptverzeichnis der Anwendung.

# Plan anlegen

Mit Klick auf "Create Plan" und dann "Create New Plan", wird ein neuer Testplan angelegt und die **Plan Details** (frei wählbare, sprechende Bezeichner für Projekt und Plan) können festgelegt werden.
![Plan Details](http://phmlabs.com/livetest/Plan/LiveTest2%20Bamboo%20Plan%20Plan%20Details.png)

Im Abschnitt **Source Repository** wird die Url des Repositories eingetragen, in welchem im Abschnitt "Ein Ant-Skript erstellen" die Ant-Konfiguration abgelegt wurde sowie die Zugangsdaten zum Repository.

![Source Repository](http://phmlabs.com/livetest/Plan/LiveTest2%20Bamboo%20Plan%20Source%20Repository.png)

Abschließend kann die **Aufrufstrategie** bestimmt werden. 
![Aufruf Strategie](http://phmlabs.com/livetest/Plan/LiveTest2%20Bamboo%20Plan%20Build%20Strategy.png)

# Task erstellen

Jeder erstellte Plan enthält bereits einen Job, dem ein Ant-Task hinzugefügt werden kann. Hier sind lediglich Ant-Ziel und Ant-Konfiguration einzutragen sowie das Verzeichnis für die Testergebnisse, das bereits in der Konfiguration von LiveTest2 angegeben wurde.
![Ant Task](http://phmlabs.com/livetest/Job/LiveTest2%20Bamboo%20Task%20erstellen.png)

Der angelegte Testplan kann nun ausgeführt werden.

