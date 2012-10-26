Bei der Entwicklung von LiveTest2 standen effiziente Schnittstellen und die Produktivität der Anwender im Mittelpunkt. Eine Anbindung an den Continuous Integration Server [Atlassian Bamboo](http://www.atlassian.com/software/bamboo/overview) ist daher sehr einfach und schnell möglich.

# Ein Ant-Skript erstellen

Die Steuerung von LiveTest2 kann z.B. über das Werkzeug [Ant](http://ant.apache.org/) erfolgen, welches sowohl für einfache also auch komplexere Anwendungsfälle geeignet ist. Ein minimales Ant-Skript kann z.B. wie folgt aussehen:

`<project name="meinLiveTestProjekt">`<br>
 &nbsp;`<target name="liveTest">`<br>
 &nbsp; &nbsp;`<exec dir="${basedir}" executable="<ANWENDUNGSPFAD>/bin/LiveTest">`<br>
 &nbsp; &nbsp; &nbsp;`<arg line="--config meineKonfiguration.yml"/>`<br>
 &nbsp; &nbsp; &nbsp;`<arg line="--testsuite meineTestsuite.yml"/>`<br>
 &nbsp; &nbsp;`</exec>`<br>
 &nbsp;`</target>`<br>
`</project>`

Anschließend wird das Skript im Repository (z.B. Git, SVN oder CVS) der zu testenden Anwendung abgelegt, z.B. in einem Ordner "Build" im Hauptbverzeichnis der Anwendung.

# Einen Plan anlegen

Mit Klick auf "Create Plan" gefolgt von "Create New Plan", wird ein neuer Testplan angelegt und die Plan Details (frei wählbare, sprechende Bezeichner für Projekt und Plan) können festgelegt werden.
![Plan Details](http://phmlabs.com/livetest/Plan/LiveTest2%20Bamboo%20Plan%20Plan%20Details.png)

Im Abschnitt Source Repository wird die Url des Repositories eingetragen, in welchem im Abschnitt "Ein Ant-Skript erstellen" die Ant-Konfiguration abgelegt wurde sowie die Zugangsdaten zum Repository.

![Source Repository](http://phmlabs.com/livetest/Plan/LiveTest2%20Bamboo%20Plan%20Source%20Repository.png)




Click Create Plan in the menu bar, and then Create a New Plan.

Every plan belongs to a project. We don't have a project yet, so choose Project > New Project, and enter details for both the project and plan.

# Einen Job anlegen

Stages "Create Job"

# Einen Task erstellen

