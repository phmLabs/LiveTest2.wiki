## Erste Schritte

# Installation
Die Installation erfolgt über folgende Befehle und installiert LiveTest2 in dem Verzeichnis LiveTest2:

<pre>
git clone git://github.com/phmLabs/LiveTest2.git LiveTest2
</pre>

Um zu prüfen, ob die Software korrekt installiert wurde empfiehlt es sich LiveTest2 mit den beiliegenden Beispiel-Tests laufen zu lassen. Hierzu verwenden sie folgenden Kommandozeilenaufruf:

<pre>
cd /path/to/LiveTest2
./bin/LiveTest --testsuite /src/examples/testsuite.yml --config src/examples/config.yml
</pre>